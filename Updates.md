# Updates

cloudSmoker2 can install firmware updates over WiFi, using Over the Air (or OTA), so you don't need to connect the device to a computer. Updates come only from the official cloudSmoker releases on GitHub. The device checks each release's signature before it installs anything, and your settings are kept through an update.

## When the device checks

The device checks for an update in two situations:

* **At start-up.** When the device powers up or restarts, it checks if it is connected to WiFi and its clock is set.
* **From Settings.** Go to `Settings` > `Check Update` to check at any time.

A start-up check is skipped while a cook is stored. This includes a power cycle or restart during a cook, because the cook is still stored. End the cook first, then restart the device or use `Check Update`.

## What the device does

When a newer release is available, the device:

1. Downloads the firmware and checks its signature against the project's public key.
2. Checks the download's size and SHA-256 hash against the signed manifest.
3. Installs the update and restarts.

If any check fails, the device keeps its current firmware and nothing is installed. A partly downloaded update is never installed.

After the restart, the device checks that the new firmware starts properly. If it hasn't finished starting up within two minutes, the device returns to the previous version automatically.

## Check Update results

| Result | Meaning | What to do |
|:--- |:--- |:--- |
| Up to date | The device already has the latest release. | Nothing. |
| Update staged | A newer release was downloaded, checked and installed. The device is restarting. | Wait for the restart. |
| Cook running | A cook is stored, so no update was started. | End the cook, then check again. |
| No Wi-Fi | The device isn't connected to WiFi. | Check the connection, then check again. |
| Clock not set | The device doesn't have the time from the network yet. | Wait for it to connect, then check again. |
| Update failed | A download, signature or file check failed. Nothing was installed. | Check again later. If it keeps failing, see [Troubleshooting](Troubleshooting). |

press or hold to return to Settings from any result.

## Versions

Each release has a version number made from its major and minor numbers: major × 100 + minor. Version 1.2 is 102, and version 1.3 is 103. The device refuses any update that isn't a higher number than its own, so it can't be replaced with an older version.

Each start-up prints the current version in the serial log.

## What you'll see in the serial log

If you connect the device to a computer over USB and open a serial monitor, the update steps are logged. An update from 1.2 to 1.3 looks like this:

```
update check: tag cloudSmoker2-stable
update check: board 102, release 103
update check: release 103 staged
update check: restarting into staged release
firmware 1.3 (version 103)
rollback guard: image confirmed
```

If the device is already up to date, the log shows `update check: up to date`, and nothing restarts.

## If an update doesn't start

Check these first:

* The device is connected to WiFi.
* The clock is set. It's set from the network when the device connects.
* No cook is stored. End the cook if you have one open.

If the device can't connect to WiFi at all, you can still install firmware over USB. The steps are in [Assembly](Assembly), step 14.

<!-- IMAGE: Settings > Check Update showing "Update staged" -->
<!-- IMAGE: Settings > Check Update showing "Cook running" -->