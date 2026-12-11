# User Interface

cloudSmoker2 has one round colour display, one rotary encoder with a press switch, and two buttons mounted on the board. Everything you do with the device happens through the encoder and the screens below.

## Controls

The encoder has two kinds of input: turning it and pressing it. The press switch recognises three press types, and each screen gives them a different meaning.

| Action | How to do it |
|:--- |:--- |
| Turn | Move between items, pages or values. |
| Press | A single press. Selects the highlighted item or confirms a value. |
| Double press | Two presses in quick succession. |
| Press hold | Press and keep it down. Cancels or backs out of the current screen. |

The two buttons on the board are for flashing and resetting. They aren't used during a cook. BOOT is shared with the display reset, so pressing BOOT can also reset the display.

Three LEDs sit on the board. The red and white LEDs show power. The yellow LED is a debug LED, which blinks. You can disconnect the red and white LEDs with the solder jumpers JP1 and JP2, which saves power.

## Launch pad

The launch pad appears when the device has finished starting and no cook is running. It shows the targets for the next cook.

* **Press** to start the cook.
* **Double press** to open Settings.

Targets come from Settings, or from the defaults if you haven't changed them. See [Targets](Running-a-Cook#targets).

## Splash screen

The splash screen appears at power-up, and after a cook ends. It shows the targets. It also shows the reason the device last restarted, which helps with diagnosing problems.

After you resume a cook, the splash shows the restored targets for three seconds before the cook screen appears.

## Cook screen

Once a cook has started, the cook screen shows the probes over four pages. Turn the encoder to move between them, and the pages wrap around.

1. **Overview.** All four probes, with the PIT ring and the power bank estimate at the bottom.
2. **PIT and MEAT1.** A larger view of each probe, with its ring filled across its band or toward its target.
3. **MEAT2 and MEAT3.** The same larger view for the other two meat probes.
4. **Cook hint.** Shows "Press Hold for cook options".

The display turns off after 15 seconds without input. The device keeps reading and uploading in the background. Turning the encoder or pressing any control wakes the display. See [Running a Cook](Running-a-Cook#screens) for how the PIT ring fills.

## Cook options

Press hold on any cook page to open the cook options. Turn the encoder to choose an option, then press to select it. Press hold cancels and returns to the cook screen.

| Option | What it does |
|:--- |:--- |
| Keep cooking | Returns to the cook screen. |
| New bank | Sets the capacity and charge of a new power bank, and resets the charge count. See [Power bank](Running-a-Cook#power-bank). |
| Keep awake | Opens the Keep Awake setting. See [Troubleshooting](Troubleshooting#the-device-switches-off-during-a-cook). |
| BLE serial | Opens the BLE Serial setting. |
| Units | Switches between Fahrenheit and Centigrade. |
| Meat target | Opens the meat target editor. |
| PIT target | Opens the PIT band editor. |
| End cook | Ends the cook. The stored cook is cleared and the targets return to their defaults. The device returns to the splash screen. This is the only way to end a cook, apart from a power cycle. |

Options that change temperatures take effect at once. The cook screen then shows the new values.

## Resume prompt

When the device starts with a cook still stored, it shows the resume prompt.

* **Press** to resume the cook with its targets and done flags.
* **Press hold** to restart. This clears the stored cook and starts from the defaults.
* **Double press** to open the cook options.

The device sends a restart alert when the prompt appears. See [Running a Cook](Running-a-Cook#alerts).

## Settings

Settings opens from the launch pad by double press. Each item is listed in the [Settings Reference](Settings-Reference). Press hold backs out one level. From the top level, press hold returns to the launch pad.

## Pages not covered here

The setup portal, the update check and the rail voltage screen are described on their own pages. See [First Setup](First-Setup), [Updates](Updates) and [Settings Reference](Settings-Reference).

<!-- IMAGE: launch pad with default targets -->
<!-- IMAGE: cook screen overview -->
<!-- IMAGE: PIT and MEAT1 zoom page -->
<!-- IMAGE: cook hint screen -->
<!-- IMAGE: cook options menu -->
<!-- IMAGE: resume prompt -->