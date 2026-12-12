# Debug Mode

Debug mode adds bench commands, extra serial output and a few test shortcuts to the firmware. It's for building and testing the device on the bench, not for cooking. A debug build is never a substitute for the production firmware.

## Which build to flash

| Build | Use it for |
|:--- |:--- |
| `cloudsmoker2` | Real cooks, gifts, and any board you rely on. Defines no debug flags. |
| `cloudsmoker2_debug` | Bench testing. Defines all the flags in the table below. |
| `cloudsmoker2_ota` | Updating a board over WiFi. Includes the OTA upload (push) service. |

Flash `cloudsmoker2` for any device that will cook. The debug build carries a flag that shortens the cool-down hold to 2 minutes, which is wrong for a real cook.

## Debug flags

All flags are set in the `cloudsmoker2_debug` environment in `platformio.ini`. Each one is a separate `-D` line, so you can comment out a single flag without affecting the others.

| Flag | Effect |
|:--- |:--- |
| `DEBUG_ADC_Temps` | Prints the raw ADC table after each reading cycle. |
| `DEBUG_COOK_CMDS` | Enables the cook and update bench commands: `cookEnd`, `cookAge`, `updatetest`, `updatecommit` and `updateinstall`. Also builds the update bench wrappers. |
| `DEBUG_BANK_DIAG` | Prints a power bank diagnostic line on each reading: average draw, remaining charge, sample count, whether the forecast alert has been sent, and Wi-Fi state. Adds no commands. |
| `DEBUG_COOLDOWN_SHORT` | Shortens the cool-down hold from 2 hours to 2 minutes. Never use for a real cook. |
| `DEBUG_BLE_STATUS` | Prints a BLE serial status line every 2 seconds: passkey, bonds and queue. |
| `DEBUG_NVS_STATS` | Prints NVS statistics to the serial monitor. |
| `DEBUG_OTA` | Prints the OTA password when it's created, and enables the `otapw` command. |
| `ENABLE_OTA` | Compiles in the ArduinoOTA upload service. |

To turn one flag off, put `;` at the start of its `-D` line in `platformio.ini`, then rebuild. To turn it back on, remove the `;`.

## Commands

The cook and update commands, and the `otapw` command, are listed in the debug table on the [Serial Commands](Serial-Commands) page. The commands in every build, such as `cookShow`, `cookInfo` and the calibration commands, are in the production table on the same page.

Commands that change stored calibration or the power bank estimate ask for a typed `yes` before they apply, in debug builds as well as production.

## Serial output

Open the serial monitor at 115200 baud before you restart the device. The log is lost on a reboot, so a monitor opened after the restart won't show the start-up lines.

Two flags add output on a timer or at start-up:

* `DEBUG_BLE_STATUS` prints the BLE status line every 2 seconds, so it's noisy during a bench test. Turn it off when you're not testing BLE.
* `DEBUG_OTA` prints the OTA password once, when it's created. It prints only if no cook is stored at the time. Copy it into your password file and don't leave it in a saved log.

`DEBUG_BANK_DIAG` adds a line on each reading. It's useful when you're checking the power bank estimate, and noisy otherwise.

## The OTA password

The device creates its OTA password the first time it needs one, and stores it in NVS. With `DEBUG_OTA`, it prints the password once. The `otapw` command prints the stored value over USB, and its reply never goes to the BLE link. Keep the password in a file outside the repository, as described in [Firmware Overview](Firmware-Overview#ota-upload).

## Testing shortcuts

These flags and commands change behaviour to make testing quicker:

* `DEBUG_COOLDOWN_SHORT` makes the cool-down alerts fire in minutes rather than hours, so the cool-down path can be checked in one sitting. Remove it before the device is used for a real cook.
* `cookAge` moves the stored checkpoint back in time, so the 12-hour stale-cook rule can be tested without waiting. Use `cookEnd` to clear a stored cook when you're done.

## Keeping production clean

Only the `cloudsmoker2_debug` environment should carry `DEBUG_` flags. If you add a new debug feature, add its flag there and document it in the table above. Flash the production build before the device leaves the bench.

<!-- No images needed on this page -->