# Pull-Update Design

This page describes how cloudSmoker2 firmware updates work: where the board looks for a release, how it decides a release is genuine, how it installs one, and how it recovers from a bad image. For what an owner sees, see [Updates](Updates). For forking, see [Forking and Modifying](Forking-and-Modifying).

## Goals

Three requirements shaped the design:

* **The project controls what is released.** Only the project's signing key can make a release that boards will install.
* **The board verifies every release before it installs it.** A user shouldn't need to edit code on the device, or trust a download.
* **A failed update doesn't leave the board unusable.** A bad image should be rejected before install, and a bad image that installs should roll back.

The board pulls releases. It doesn't accept pushes. Each board checks for an update when it starts, and on request from Settings. It doesn't check on a timer, because most devices are used for a few cooks at a time.

## Release channel

Releases live on GitHub, in the `cwgstreet/cloudSmoker` repository.

* **Stable tag** `cloudSmoker2-stable` holds the manifest for the current release. Boards read only this tag.
* **Versioned tags** `cloudSmoker2-major.minor`, such as `cloudSmoker2-1.3`, each hold one release's manifest, signature and firmware image.
* **Test tags** use a pattern that boards never read, so test builds can be published without reaching any device.

A board only accepts image URLs under the project's release prefix, which is set in `lib/pullupdate/release_source.h`.

## Version numbers

A version is an integer made from the major and minor numbers:

```
version = major × 100 + minor
```

Version 1.2 is 102, and version 1.3 is 103. The firmware carries the integer and a display name in `lib/pullupdate/firmware_version.h`, and both change together for each release.

A board refuses any manifest whose version isn't higher than its own. That blocks replaying an old release, and it means a bad release is fixed by publishing a higher version, not by reinstalling an older one.

## The manifest

The manifest is a plain text file of ten `key=value` lines, in a fixed order. The parser is strict. Any extra or missing line, any space around `=`, any value outside its allowed form, or any line over the length limit causes the whole manifest to be refused.

```
schema=1
product=cloudSmoker2
board=cloudsmoker2-pcb
version=103
version_name=1.3
image_name=cloudsmoker2-103.bin
image_size=1234567
image_sha256=<64 lowercase hex characters>
image_url=https://github.com/cwgstreet/cloudSmoker/releases/download/cloudSmoker2-1.3/cloudsmoker2-103.bin
key_id=<16 lowercase hex characters>
```

| Field | Checked against |
|:--- |:--- |
| `schema` | Must be `1`. |
| `product` | Must be `cloudSmoker2`. |
| `board` | Must be `cloudsmoker2-pcb`, which identifies the board's pin layout. |
| `version` | Must be higher than the board's own version. |
| `version_name` | Display name only. |
| `image_name` | Lowercase file name. |
| `image_size` | Size of the firmware image in bytes. |
| `image_sha256` | SHA-256 of the firmware image. |
| `image_url` | Must start with the project's release prefix. |
| `key_id` | Must match the key the board was built with. |

The manifest is at most 1024 bytes, and no line may exceed 200 bytes.

The board checks the manifest's signature before it reads any field. The signature covers the exact bytes of the file, so nothing in the manifest is trusted until the signature has verified.

## Signatures

Releases are signed with ECDSA on the P-256 curve, using SHA-256. The public key is compiled into the firmware in `lib/pullupdate/release_keys.h`. The private key stays with the project and is never committed to the repository. A release is valid only if its manifest signature verifies with that public key.

The `key_id` field identifies which key signed the release. A board built for one key rejects releases signed with another.

## Downloading

The board downloads in two steps, following GitHub's redirect:

1. The first request goes to `github.com`. The board reads the redirect manually, and checks that the redirect target's host is on the allowed list before it connects.
2. The second request goes to the release file host, where the image is served from a signed URL. The board fetches it immediately. It never stores the signed URL, because it expires after about an hour.

Both connections use HTTPS, and each is checked against a pinned root certificate, not an intermediate or leaf certificate. The two roots are ISRG Root X1, which signs the release file host, and USERTrust ECC, which signs `github.com`.

## Installing

The image streams straight into the firmware update slot, and its SHA-256 is computed as it arrives. The board commits the update only if the hash matches the signed manifest. If the hash doesn't match, or the download fails part way, the update is aborted and nothing is installed.

The board doesn't update during a cook. A stored cook blocks both the boot-time check and the manual check.

After a successful install, the board restarts into the new firmware.

## Rollback

The firmware marks a new image as pending after install. It confirms the image once two minutes have passed with the health check satisfied. The health check is that the Bluetooth serial service has started, or that it's switched off in Settings. If the check fails, the board reverts to the previous image on the next restart.

This is a basic check. It confirms that start-up finished, and it doesn't test the display, the probe inputs or the Wi-Fi connection. The project accepts that limit for a hobbyist device.

## What the design doesn't protect against

* **Physical access.** Anyone with the board and a serial connection can reflash it. The design doesn't use secure boot or flash encryption, which is a deliberate choice for a hobbyist device.
* **A compromised signing key.** Anyone holding the private key can publish a release that boards will install. Keep the key offline, and keep an encrypted backup.
* **A bad release that passes the checks.** Signing and hash checks confirm where a release came from and that it arrived intact. They don't confirm it works. Test each release on a board before you publish it.

## Forking

A fork needs its own release address and signing key before its releases will work. See [Forking and Modifying](Forking-and-Modifying) for the steps.

## Source files

| File | Role |
|:--- |:--- |
| `lib/pullupdate/release_source.h` | Release URL prefix. |
| `lib/pullupdate/release_keys.h` | Public key and pinned roots. |
| `lib/pullupdate/firmware_version.h` | This build's version number and name. |
| `lib/pullupdate/manifest_parser.cpp` | Strict manifest parser. |
| `lib/pullupdate/signature_check.cpp` | Signature verification over the raw manifest bytes. |
| `lib/pullupdate/redirect_check.cpp` | Manual redirect handling and host check. |
| `lib/pullupdate/image_download.cpp` | Streaming download and SHA-256 check. |
| `lib/pullupdate/rollback_guard.cpp` | Pending image, health check and rollback. |
| `lib/pullupdate/update_check.cpp` | The update chain used by the boot check and by Settings. |