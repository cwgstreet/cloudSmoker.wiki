# Running a Cook

This page covers a cook from start to finish: setting targets, reading the screens, understanding the alerts and ending the cook. Before you start, check that the device is connected to WiFi and that ThingSpeak and ntfy are set up, as described in [First Setup](First-Setup).

## Starting a cook

1. Plug in the probes you're using. An empty jack is ignored in measurements and alerts, so unused jacks don't cause problems.
2. Check the power bank. See [Power bank](#power-bank) below.
3. Check the targets on the launch pad, or enter your own in Settings. See [Targets](#targets) below.
4. On the launch pad, press to start the cook.

The splash screen shows the targets for the cook, then the launch pad appears on the next encoder move.

On the launch pad, press to start a cook or double-press to go to Settings.

## Units

The default units are degrees Fahrenheit. To switch to Celsius, double-press on the launch pad to open Settings, then go to `Settings` > `Units` and toggle to Centigrade.

## Targets

Targets are either entered in Settings or accepted from the defaults. The defaults are common brisket values, and they appear on the launch pad, so you can start a cook without changing anything.

**PIT minimum and maximum.** The pit band is set with a minimum and a maximum. The defaults are 225°F minimum and 250°F maximum. The minimum can be set to Off, which disables the low-temperature alert. The minimum and maximum must be at least 5°F apart.

**Meat targets.** Each meat probe has its own done target. The default is 203°F. The editor accepts 115 to 220°F, or 46 to 104°C in metric. A target below 145°F shows a warning, because 145°F is the USDA minimum for whole cuts. You can still save a lower target if you need one.

Targets are saved when the cook starts and whenever you change them. Targets and the done flags are kept for the cook. Units are kept between cooks, but the targets and PIT band return to their defaults for each new cook.

See [Settings Reference](Settings-Reference] for a details on all settings.

## Screens

The cook screen shows the probes over sequential pages. Turn the encoder to move between them. Dots along the bottom show which page you're on, as on the settings screen.

The PIT ring fills across the band from minimum to maximum. If the minimum is Off, the ring fills from 50°F.

Turning the encoder after the display has gone to sleep wakes it to the overview screen without moving to the next page.

The encoder knob is also a press switch with three press types:

1. Press
2. Double press
3. Press hold

The screen usually shows which press types are available. A press hold generally interrupts a cook. In Settings, it backs out to the top-level settings menu.

## Alerts

Alerts go to the ntfy topic set in [First Setup](First-Setup). A blank topic turns all phone alerts off. Alerts that come up while the device is offline are sent once it reconnects. The restart alert is the exception, because it isn't sent offline.

| Alert | When it fires | How often |
|:--- |:--- |:--- |
| Meat done | A meat probe reaches its done target | Once per probe per cook |
| PIT out of range | PIT stays outside its band for 5 minutes | Once per excursion. Clears when PIT returns inside the band |
| Cooling warning | A probe that has been at or above 150°F since it was done falls below 150°F | Once per cool-down. Re-arms when the probe rises above 150°F again |
| Cooling danger | A done probe falls below 140°F | Once per Meat Rest cool-down. Gives the minutes left before the discard alert.  Based on USDA recommendations|
| Discard | A probe has been below 140°F for two hours | Once per Meat Rest cool-down. Only sent when the clock is set.  Based on USDA recommendations |
| Probe lost | A probe that gave data earlier in the cook gives no reading for two checks | Once per loss. Re-arms when the probe reads again |
| Power bank | The estimated charge won't last a 14-hour cook at the current draw | Once per cook, from 10 minutes after the cook starts |
| Restart during cook | The device restarts with a cook still stored | Once per restart |

Some notes on the cooling alerts:

* Cooling alerts only apply to a probe that has been at or above 150°F after it reached its done target. A cut that never gets that hot gets no cooling alerts.
* If the clock isn't set, the danger alert says to store or reheat now and discard if in doubt. The discard alert isn't sent, because the two hours can't be timed.
* Reheating a probe above 141°F clears its cool-down timer, so a later cool-down can alert again.

The PIT alert delay stops false alerts when you open the lid. If the PIT alert keeps firing, check that the pit probe is clear of the firebox and sitting at grate height.

The device checks for done and cooling about once a minute, so an alert can arrive up to a minute after the event.

Typical alert text, so you can recognise them:

```
MEAT1 reached 203F (target 203F)
PIT out of range: 215F (band 225-250F for 5 min)
MEAT1 at 149F: approaching danger zone. Act now: wrap, cool, then store or reheat.
MEAT1 fell below 140F 12 minutes ago. Store or reheat within 108 minutes.
MEAT1 has been below 140F for over 2 hours. USDA recommends discarding it due to food safety concerns.
MEAT2 probe lost during cook: no reading for 2 checks. Check the probe and jack.
Power bank may not last a 14 h cook: estimated 9 h left at 350 mA
cloudSmoker2 restarted during a cook. Resume prompt is waiting on the device: tap to resume, hold to restart.
```

A probe that is unplugged is excluded from all alerts and shows NO DATA instead.

## Power bank

The device keeps a running estimate of the power bank's remaining charge. It starts from the capacity and charge you enter, and it subtracts what the device has drawn since the cook started. This is a rough guide, not a measurement.

Set the capacity and the current charge in `Settings` > `Power Bank`. The defaults are 10,000 mAh and 100%. Charge resets to 100% after each cook, so enter the current charge before you start a new cook.

When you start a cook, the device checks whether the bank will last 14 hours. If it looks unlikely to, you get one alert. Cooks longer than 14 hours keep running, and the device keeps reporting.

If you swap in a new bank during a cook, use Reset charge (see [Ending a cook](#ending-a-cook)). Swapping the bank reboots the device.

## Ending a cook

Press hold on the cook screen and confirm `End cook`. The device returns to the new cook setup.

`Reset charge` is on the same press-hold menu. It resets the power bank estimate and keeps the targets and done flags, which is useful after swapping banks mid-cook.

## If the device restarts mid-cook

When the device powers up with a cook still stored, it shows a resume prompt. Press to resume the cook with its targets and done flags. Press hold to restart with new settings.

If the device restarts more than 12 hours after the last saved reading, it closes the cook without asking. Otherwise a restart won't lose the cook.

If the device starts offline, it resumes the cook and shows the time as unverified until it reconnects and gets the time from the network.

## Watching remotely

The ThingSpeak dashboard keeps updating during the cook, so you can follow it from any browser on a phone, tablet or computer. See [ThingSpeak Dashboard](ThingSpeak-Dashboard).

<!-- IMAGE: cook screen overview with PIT ring and probe values -->
<!-- IMAGE: probe pages showing dots at the bottom -->
<!-- IMAGE: launch pad with default targets shown -->
<!-- IMAGE: example ntfy alert on phone -->
<!-- IMAGE: resume prompt on power-up -->
<!-- IMAGE: Settings > Power Bank screen -->
<!-- IMAGE: End cook confirmation -->