# Testing

This page records how cloudSmoker2 is tested before a release. It covers bench tests on the device, tests of the firmware update path, and the test cook that comes last. Each release should pass the bench tests and the update tests before it's published. Results are logged at the end of the page.

## Test setup

* **Build:** the production `cloudsmoker2` build unless a test says otherwise. Tests that need a shortened timer or a bench command use the `cloudsmoker2_debug` build, and the page says so. Debug builds are never used for a real cook.
* **Firmware version:** record the version from the serial log at start-up, for example `firmware 1.2 (version 102)`.
* **Probes:** the 1 MΩ Maverick-compatible probes described on [Safety and Probes](Safety-and-Probes). Test each probe jack with its own probe.
* **Power:** a USB-C power bank, at the capacity and charge you've entered in Settings.

## Bench tests

Run these on the bench before a cook. A test passes only when the expected result is seen on the device or in the serial log.

| Area | Test | Expected result | Result |
|:--- |:--- |:--- |:--- |
| Start-up | Power on from the power bank | Splash screen shows the targets, then the launch pad | |
| Display | Turn the encoder through the screens | Display is clear across its full area, and pages advance without skipping | |
| Controls | Press, double press and press hold on the launch pad and cook screen | Each press type does what the page describes | |
| Probe insertion | Leave a jack empty, then plug in a probe | Empty jack reads NO DATA. Plugged probe reads a temperature | |
| Readings | All four probes at room temperature | Each reads plausibly, within a few degrees of the others | |
| Calibration | Ice and boil calibration for each probe | Corrections are stored, and readings match the reference points | |
| Done alert | Meat probe in hot water above a low done target | One done alert is sent, with the probe name and temperature | |
| Done alert | Probe cools below its target, then reheats | No second done alert is sent | |
| PIT alert | PIT held outside the band for 5 minutes | One alert is sent. It clears when PIT returns inside the band | |
| PIT alert | PIT outside the band for under 5 minutes | No alert is sent | |
| Probe lost | Unplug a probe that has given data during the cook | Probe lost alert after two checks. Re-arms when the probe is plugged in again | |
| Cooling | Probe above 150°F after done, then cooled. Debug build with `DEBUG_COOLDOWN_SHORT` | Cooling warning at 150°F, cooling danger at 140°F, discard reminder after the shortened hold | |
| Power bank | Estimate with a low capacity entered | Power bank alert appears once, from 10 minutes after the cook starts | |
| Resume | Power cycle with a stored cook | Resume prompt. Press resumes, press hold restarts from defaults, double press opens Cook Options | |
| Stale cook | Debug build: `cookAge` set past 12 hours, then power cycle | Cook closes without a prompt, and targets return to defaults | |
| Connectivity | Wi-Fi setup through the portal | Device joins the network and the portal closes | |
| ThingSpeak | Device running for 10 minutes | Eight fields update each minute, and the values match the display | |
| ntfy | Test notification from a terminal, then a device alert | Both arrive on the phone | |
| BLE | Pair with a phone and send `help` | Six-digit passkey matches the display. Commands are accepted once paired | |
| Settings | Change each Settings item and restart | Each change persists, except where Settings Reference says it resets | |

## Firmware update tests

These tests confirm the update path refuses what it should and installs what it should. Run them with a test release, not the stable release.

| Test | Expected result | Result |
|:--- |:--- |:--- |
| Signed test release dry run (`updatetest`, debug build) | Manifest and signature verify, image hash matches, nothing is staged | |
| Release with the same or a lower version (`updatecommit`, debug build) | Refused as not newer | |
| Manifest with a bad signature | Refused before any field is parsed. Board keeps running its current firmware | |
| Image with a wrong hash | Download is aborted, nothing is installed | |
| Image that fails its start-up checks | Board returns to the previous version after the restart | |
| Check Update with a cook stored | Refused with "Cook running". Nothing downloads | |
| Boot check with a higher release published | Release is staged, the board restarts, and the new version runs | |

## Test cook

The test cook is the last check before the device is used for real cooks. It's a dress rehearsal, not a first test, so the bench tests above should all have passed first.

During the cook, check these:

* Each probe reads a plausible temperature throughout the cook, and the ThingSpeak dashboard keeps up with the display.
* Alerts arrive on the phone when they should, and only then.
* Keep Awake is on or off as intended, and the device stays powered for the whole cook.
* The power bank estimate is reasonable at the end of the cook compared with the bank's actual charge.

Record any unexpected behaviour before you change anything. Then decide whether it needs a firmware change, a documentation change, or nothing.

## Results log

Add a row for each test run. Keep the older rows, so the history is visible.

| Date | Firmware version | Build | Tester | Summary |
|:--- |:--- |:--- |:--- |:--- |
| | | | | |