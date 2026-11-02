# cloudSmoker Ver2: Probe Calibration

## Status

| Part | Status |
|---|---|
| Gain/offset model, NVS storage, serial commands (`cal`, `calShow`, `calReset`, `railV`) | Working on the bench |
| Rail voltage setting (`railV`) | Working. Currently typed in by hand |
| Probe menu, double-press reset | Working |
| Ice point capture (on device) | Working. Settling test confirmed |
| Boil point capture and result screen | Written, flow tested. Save path not yet tested |
| INA226 bus voltage as the live rail reference | Not started |
| Start-up guide | To follow once the above is settled |

Nothing has been saved to a probe yet. Every probe still reads gain 1.0 and offset 0.0.

---

## Overview

The Steinhart-Hart calculation provides a good polynomial temperature - resistance curve fit for a nominal probe. However, in the real world, real probes vary due to construction tolerances, and the reference voltage the calculation depends on also varies. A two-point linear correction removes most of both errors.

Each probe gets two numbers, a gain and an offset. The firmware applies them after the Steinhart-Hart step, in °F:

````
T_corrected = gain x T_measured + offset
````

Gain and offset are stored per probe in the ESP32's flash (NVS), so they survive power cycles.

---

## Calibration model

Both values are in °F, which is the firmware's working unit. Converting to °C only happens at output.

Limits are checked before anything is saved:

- Gain: 0.9 to 1.1
- Offset: -9 to +9 °F

A value outside these limits is rejected and nothing is written. The limits stop a typo from wrecking every reading. They are not a check on the calibration itself.

---

## Reference voltage (rail)

The Steinhart-Hart calculation needs the voltage that feeds the thermistor divider. The divider is biased from the +5 V rail, so the rail value goes into every temperature calculation.

The rail is not 5.00 V. On my board it measured 5.09 V with a multimeter, and the power bank output will move with load and charge state.

This matters most at the cold end. Near freezing 32 °F (0 °C), each millivolt of rail error moves the reading by about 0.2 °F. A rail that is 0.09 V high put the ice point about 20 °F out. The probe was fine. The reference was wrong.

:warning: For now, the voltage rail is set by hand:

````
railV 5.09
````

Range is 4.5 to 5.5 V. The value is stored in NVS.

The plan is to replace the typed value with the INA226 bus voltage reading. The INA226 sits on the load side of the shunt, so it reads the same rail that feeds the thermistors.

---

## Calibrated Equipment Needed

- Crushed ice and water, for the ice point
- Boiling water, for the boil point. Stovetop is fine
- A reference thermometer. I use a ThermoPro TP19W which is rated ±0.9 °F from 32 to 212 °F
- A multimeter for checking the rail. I use an Bryson EEVBlog BM235 which is ±(0.3% + 2 digits) on DC volts, which is about ±17 mV at 5 V
- Container for the ice bath and a pot for the boil
- Probe tags, one per probe, labelled to match the jack (probe tag 3D print files [here](https://github.com/cwgstreet/cloudSmoker/blob/main/Enclosure/print_files/zip_probe_labels/zip-probe_label-v2-w12-30x35(4%20labels).3mf)

---

## Procedure: 

This is the normal method and done on the **cloudSmoker2** device using the user interface. Everything is done with the encoder and button, before a cook starts.

Calibration is reached from the launch pad, through _**settings**_. Once a cook has started, settings are locked and cannot be changed.

1. Go to **Settings > Calibrate**.
2. Pick the probe (PIT, MEAT1, MEAT2 or MEAT3). Ensure the probe label and jack label match.
3) A single press starts its calibration. A double press resets that probe to gain 1.0 and offset 0.0.

### Step 1: ice point

1. Make the ice bath. Use plenty of ice (preferably crushed), and stir it to a slush. A watery bath can sit at 33 °F, so keep ice in it until the reference reads as close to 32 °F as you can get.  The ice bath will not warm until all ice is melted.
2. Put the probe in, clear of the container walls.
3. Press once to start calibration wizard.
4. The screen shows **Settling...** with a live reading. A reading is taken about once a second.
5. The capture accepts when the last 10 readings span less than 0.5 °F. The screen then shows **Captured** with the value.
6. Press to continue. Hold Press to cancel - it will take you back to the Settings menu.

If a stable reading cannot be obtained, the capture times out after two minutes and shows **Timed out**. If the probe is unplugged, the screen shows **Check probe**.

### Step 2: boil reference

The reference is the temperature the water actually boils at, read from the reference thermometer.  This is important as altitude affects the boiling temperature so specifying the boil temp corrects for altitude.

1. Bring water to a steady slow rolling boil on a stove top.  The boiling temperature will be steady as long as the water stays boiling.
2. Using your reference thermometer, measure the boiling temperature away from the pot sides.  
3. Set the encoder to the measured reference temperature reading of the boiling water. The permitted encoder boiling temp ranges is from 185 to 215 °F and stops at both ends, with no wrap.
2. Press to set the reference.

At sea level the boil is 212 °F. It drops by roughly 1.8 °F for every 1,000 ft (300 m) of elevation, so the reference has to be entered, not assumed.

### Step 3: boil point

1. Bring the water to a rolling boil on the stovetop. Use plain tap water. Salt raises the boiling point slightly.
2. Put the probe in the boil, clear of the pot walls and the bottom.
3. The same settling test runs. The screen shows **Captured** when it's done or "--- timed-out" if a stable measurement cannot be obtained.
4. The capture accepts when the last 10 readings span less than 0.5 °F. The screen then shows **Captured** with the value.
5. Press to continue, or hold to cancel.

### Step 4: result

The result screen shows the gain and offset calculated from the two captures, with the probe name.

- **Press** to save.
- **Hold** to cancel without saving anything.

If the two captures are less than 100 °F apart, the screen shows **Readings too close** and nothing can be saved.

---

## Procedure: serial (service and development)

The same values can be entered over USB, using the PlatformIO serial monitor. This is useful for bench work and for setting a value directly.

Type `help` into the serial terminal for the command list. The device echoes what you type.

| Command | Action |
|---|---|
| `calShow` | Show the rail voltage and the gain and offset for all probes |
| `calReset` | Return all probes to gain 1.0 and offset 0.0 |
| `cal <probe> <gain> <offset>` | Save one probe, e.g. `cal MEAT1 1.0526 -5.47` |
| `railV <volts>` | Set the measured rail, e.g. `railV 5.09` |
| `help` | Show the command list |

Commands are case-sensitive, except the probe name.

---

## Coefficient calculation

Let `M1` be the probe's reading in the ice, and `M2` its reading in the boil, both in °F. Let `T2` be the boil reference from the reference thermometer.

````
gain   = (T2 - 32) / (M2 - M1)
offset = 32 - gain x M1
````

Worked example. Ice reads 35.6 °F, boil reads 206.6 °F, and the reference reads 212 °F:

````
gain   = (212 - 32) / (206.6 - 35.6) = 180 / 171 = 1.0526
offset = 32 - 1.0526 x 35.6 = -5.47
````

Enter it with:

````
cal MEAT1 1.0526 -5.47
````

---

## Probe identification

The firmware cannot tell one thermistor from another. It only sees the jack.

Each probe has a tag, and each jack has a label:

| Jack | Label | Probe |
|---|---|---|
| 1 | PIT | Pit probe |
| 2 | MEAT1 | Meat probe 1 |
| 3 | MEAT2 | Meat probe 2 |
| 4 | MEAT3 | Meat probe 3 |

Calibration is saved against the probe's name, which is set by its jack. Put the probe with the matching tag in the matching jack, every time. If probes are swapped, the calibration follows the jack, so recalibrate.

---

## Ice and boil notes

- **Ice.** An ice bath holds at 32 °F (0 °C) only while ice is present. Once it's mostly water it drifts up. Top up the ice before you capture.
- **Boil.** Water boils at 212 °F (100 °C) only at sea level. The boiling reference temperature must be measured with an accurate reference thermometer, so altitude is handled automatically.
- **Probe depth.** Put the tip fully in, and keep the plug and jack dry.
- **Connections.** Check the plug is fully home. A plug that is partly seated can drift in resistance, and the settling test will refuse a capture when it does.

---

## Checks and expected results

Before you trust a calibration:

1. **Rail.** `calShow` shows the rail you entered. Check it against the multimeter at the TP5 test point.
2. **Ice.** After calibration, the probe should read about 32 °F in the ice, within about 1 °F of the reference thermometer.
3. **Boil.** After calibration, the probe should read the boil reference, within about 1 °F.
4. **Other probes.** Put all four probes in the same bath. They should agree within about 1 °F. Differences are what the per-probe factors correct.

If one probe differs from the others by more than a degree or two, check the jack and the plug before you recalibrate.

---

## Accuracy

| Condition | Typical accuracy |
|---|---|
| Uncalibrated | ±1 to 3 °C |
| After calibration | Target ±0.5 °F, limited by the reference |

The calibration can only be as good as the reference used to make it. The ThermoPro TP19W is ±0.9 °F from 32 to 212 °F, so expect the result to be within about that of the reference.

The rail reference is the other limit. Once the INA226 reading replaces the typed rail, the rail error should drop to a few millivolts, which is well inside the reference error.

---

## Next Steps
:construction: 
- Save path tested end to end
- INA226 bus voltage replaces the typed rail value
- Boil point confirmed against the reference at altitude
- Start-up guide, as a simple step-by-step flow
````
````