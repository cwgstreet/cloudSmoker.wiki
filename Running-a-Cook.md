# Running a Cook

This page covers a cook from start to finish: setting targets, reading the screens, understanding the alerts and ending the cook. Before you start, check that the device is connected to WiFi and that ThingSpeak and ntfy are set up, as described in [First Setup](First-Setup).

## Starting a cook

1. Plug in the probes you're using. An empty jack is ignored in measurements and alerts, so unused jacks don't cause problems.
2. Check the power bank. See [Power bank](#power-bank) below.
3. On the launch pad screen, set the targets (see below) and select Start cook.

The splash screen shows the targets for the cook, then the launch pad appears on the next encoder move.

## Units
The default units are degrees Fahrenheit.  After the launch pad screen, enter settings screen by a double-press of the encoder button.  Go to `Settings` > `Units` to toggle units to Centigrade.  

## Targets

**PIT minimum and maximum.** The pit band is set with a minimum and a maximum. The defaults are 225°F minimum and 250°F maximum. The minimum can be set to Off, which disables the low-temperature alert. The minimum and maximum must be at least 5°F apart.

**Meat targets.** Each meat probe has its own done target. The default is 203°F. The editor accepts 115 to 220°F, or 46 to 104°C in metric. A target below 145°F shows a warning, because 145°F is the USDA minimum for whole cuts. You can still save a lower target if you need one.

Targets are saved when the cook starts and whenever you change them. Targets and the done flags are kept for the cook. Units are kept between cooks, but the targets and PIT band return to their defaults for each new cook.

## Screens

The cook screen shows the probes over sequential pages. Turn the encoder to move between them. Dots along the bottom show which page you're on, as on the settings screen.

The PIT ring fills across the band from minimum to maximum. If the minimum is Off, the ring fills from 50°F.

Turning the encoder after the display has gone to sleep wakes it to the overview screen without moving the focus screen.

## Alerts

Alerts go to the ntfy topic you set in First Setup. Each alert is sent once, not repeated on every reading.

| Alert | When it fires | Clears when |
|:--- |:--- |:--- |
| PIT out of band | PIT stays below the minimum or above the maximum for 5 minutes | PIT returns inside the band |
| Meat done | A meat probe reaches its done target | Sent once per probe for the cook |
| Cooling | Cooling warnings after a cut is done, at 150°F and 140°F | Follows the cooling sequence (see the note below) |
| Discard reminder | 2 hours after a cut is done, if it hasn't cooled | Follows USDA cooling guidance |

The 5-minute delay on the PIT alert stops false alerts when you open the lid. If the PIT alert keeps firing, check the probe is in the band area and not against the firebox.

A probe that's unplugged is excluded from alerts. It shows NO DATA instead.

## Power bank

The device keeps a running estimate of the power bank's remaining charge. It starts from the capacity and charge you enter, and it subtracts what the device has drawn since the cook started. This is a rough guide, not a measurement.

Set the capacity and the current charge in `Settings` > `Power Bank`. The defaults are 10,000 mAh and 100%. Charge resets to 100% after each cook, so enter the current charge before you start a new cook.

When you start a cook, the device checks whether the bank will last 14 hours. If it looks unlikely to, you get one alert. Cooks longer than 14 hours keep running, and the device keeps reporting.

If you swap in a new bank during a cook, use Reset charge (see [Ending a cook](#ending-a-cook)). Swapping the bank reboots the device.

## Ending a cook

Hold-press on the cook screen and confirm `End cook`. The device returns to the new cook setup.

`Reset charge` is on the same hold menu. It resets the power bank estimate and keeps the targets and done flags, which is useful after swapping banks mid-cook.

## If the device restarts mid-cook

When the device powers up with a cook still stored, it shows a resume prompt. Tap to resume the cook with its targets and done flags. Hold to restart with new settings.

If the device restarts more than 12 hours after the last saved reading, it closes the cook without asking. Otherwise a restart won't lose the cook.

If the device starts offline, it resumes the cook and shows the time as unverified until it reconnects and gets the time from the network.

## Watching remotely

The ThingSpeak dashboard keeps updating during the cook, so you can follow it from a phone or laptop. See [ThingSpeak Dashboard](ThingSpeak-Dashboard).

<!-- IMAGE: cook screen overview with PIT ring and probe values -->
<!-- IMAGE: probe pages showing dots at the bottom -->
<!-- IMAGE: launch pad with targets set -->
<!-- IMAGE: example ntfy alert on phone -->
<!-- IMAGE: resume prompt on power-up -->
<!-- IMAGE: Settings > Power Bank screen -->
<!-- IMAGE: End cook confirmation -->