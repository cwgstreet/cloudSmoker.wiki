# Forking and Modifying

This page is for anyone who wants to change cloudSmoker2 and run their own firmware, or publish their own releases. Read [Pull-Update Design](Pull-Update-Design) first. It explains how the update system works, and the steps below refer to it.

You can change the firmware freely under the GPLv3 licence. Two things need extra care: the release channel, and the signing key. A fork that copies the project's key or release address will install releases it doesn't control, or will accept releases from the project that you didn't intend. Work through the steps in order.

## What you need

* A GitHub account, and a repository for your fork that you control. The releases are published from this repository, so its name and owner matter.
* OpenSSL, for generating the signing key and signing manifests.
* PlatformIO, for building the firmware.
* A board to test on. Keep a USB cable to hand, so you can reflash a board that refuses an update.

## 1. Decide your release address

The board accepts update images only from one address prefix. Set it to your repository:

```
https://github.com/<your-user>/<your-repo>/releases/download/
```

Change `RELEASE_URL_PREFIX` in `lib/pullupdate/release_source.h` to this value. Forks that keep the project's prefix will accept image URLs pointing at the project's releases, and that's almost never what you want.

## 2. Create a signing key

Generate a P-256 key pair on your own computer:

```bash
openssl ecparam -name prime256v1 -genkey -noout -out release.key
openssl ec -in release.key -pubout -out release.pub
```

Keep `release.key` outside the repository. Make an encrypted backup somewhere safe. Anyone with this file can sign a release that your boards will install, and you can't revoke it from the board.

## 3. Put your key in the firmware

Edit `lib/pullupdate/release_keys.h`:

* Replace `RELEASE_PUBKEY_PEM` with the contents of `release.pub`.
* Replace `RELEASE_KEY_ID` with your key's ID. The key ID is a 16-character lowercase hex value, and the manifest must carry the same value.

The pinned root certificates in the same header can stay as they are, because they cover GitHub's own certificates. Change them only if GitHub changes its certificate chain.

**Remove the project's public key.** A fork that still has it can't safely share boards with the project, and the key is public.

## 4. Check the product and board names

The manifest parser checks two names against fixed strings in `lib/pullupdate/manifest_parser.cpp`:

* `product` must be `cloudSmoker2`.
* `board` must be `cloudsmoker2-pcb`.

Keep both if your fork uses the same PCB pin layout. If your fork changes the pin layout, change `board` to a name of your own. A board built for the project's layout should refuse your releases, and your boards should refuse the project's. Changing `product` is only needed if you rename the device.

## 5. Build a test release

Set the version in `lib/pullupdate/firmware_version.h`. Use the integer form, major × 100 + minor, and the display name:

```c
#define FIRMWARE_VERSION 101
#define FIRMWARE_VERSION_NAME "1.1"
```

Build the production environment, then produce the image and its size and hash:

```bash
pio run -e cloudsmoker2
cp .pio/build/cloudsmoker2/firmware.bin cloudsmoker2-101.bin
stat -c %s cloudsmoker2-101.bin
sha256sum cloudsmoker2-101.bin
```

Write `manifest.txt` with the ten fields in the order given in [Pull-Update Design](Pull-Update-Design#the-manifest). The `image_url` must start with your release prefix. Then sign it:

```bash
openssl dgst -sha256 -sign release.key -out manifest.sig manifest.txt
openssl dgst -sha256 -verify release.pub -signature manifest.sig manifest.txt
```

The second command should print `Verified OK`. If it doesn't, don't publish.

## 6. Publish a test release

Create a GitHub pre-release with a test tag, such as `myfork-test-101`, and attach `manifest.txt`, `manifest.sig` and `cloudsmoker2-101.bin`. Test tags don't match what the boot check reads, so a board running normal firmware won't pick the release up. Test on a board that runs a debug build, which has the bench update commands.

On the board, check the log for each step:

* the manifest and signature are fetched and verified
* the manifest parses
* the image downloads, and its hash matches

Then check the update is refused when the version is not higher than the board's own. That confirms the version gate works.

## 7. Publish a stable release

When the test release works on a board, publish the release for real:

1. Create a versioned tag and release, such as `<your-repo>-1.1`, with the same three files.
2. Point your stable tag, `cloudSmoker2-stable` in the project's code, at the manifest for that version. Use the stable tag name from `update_check.cpp` if you have changed it, and keep it consistent with the release you publish.
3. Install the firmware on one board by USB first. Then use Check Update on that board to confirm it sees your stable release.

Boards read the stable tag, not GitHub's Latest flag. You can mark a release as Latest for visitors, but it doesn't change what boards install.

## Moving forward

* **Bump the version every release.** A board refuses any update that isn't a higher version. To fix a bad release, publish a higher version. You can't reinstall an older one.
* **Test before you publish.** A release passes the signature and hash checks as long as it was signed correctly. Those checks don't show that the firmware works.
* **Keep the key safe.** If the private key leaks, rotate it: generate a new pair, change the key in your firmware, and reflash every board by USB.

## If a board refuses your update

Check the serial log. The usual causes are:

* the manifest signature doesn't match your public key, which means the key in the firmware and the key used to sign don't match
* the `key_id` doesn't match `RELEASE_KEY_ID`
* the `product` or `board` field doesn't match the strings in the parser
* the version isn't higher than the board's own
* the `image_url` doesn't start with your release prefix
* the image hash or size doesn't match the manifest

<!-- No images needed on this page -->