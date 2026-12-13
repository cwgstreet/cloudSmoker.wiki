# Probe Calibration

To further improve temperature measurement accuracy, cloudSmoker2 provides the facility to calibrate temperature probes. This helps correct for manufacturing variance or sensor drift with use over time (thermal ageing, cycling stress, etc.)

A linear temperature correction approach is applied based on two known calibration points: the ice point and the boiling point. Each temperature probe has two stored numbers, a gain and an offset. The firmware applies them to every reading, after the Steinhart-Hart step:

```
T_displayed = gain x T_measured + offset
```

Calibration is optional. A probe that has never been calibrated uses the factory curve, with gain 1.0 and offset 0.0.

---

## How the numbers are found

Two readings fix both numbers.

- **Ice point:** a settled reading in a slurry of crushed ice and water. The reference is 32.0 F.
- **Boil point:** a settled reading in a rolling boil. The reference is the boiling temperature you enter from a reference thermometer. Entering the reference, rather than assuming 212 F, handles altitude automatically.

```
gain   = (boil_ref - ice_ref) / (boil_meas - ice_meas)
offset = ice_ref - gain x ice_meas
```

`meas` values are the factory-curve readings taken during each stage. `ref` values are the known temperatures.

With only one point, the gain stays at 1.0:

- **Boil only:** offset = boil_ref - boil_meas
- **Ice only:** offset = ice_ref - ice_meas

Limits are checked before anything is saved:

- Gain: 0.9 to 1.1
- Offset: -9 to +9 F

A result outside these limits is refused and nothing is written.

---

## Settling

Each probe is captured by its own settling test. The last 10 readings, taken about one per second, must have a standard deviation under 0.3 F. Once they do, the mean of those readings is the captured value.

Ice readings are refused if they fall outside 28 to 36 F. Boil readings are refused if they differ from the boil reference by more than 5 F. A refused point is not stored, and the screen shows the reason.

The rail voltage is averaged across the capture window. Near 32 F, each millivolt of rail error moves a reading by about 0.2 F, so the averaging matters most at the ice point.

---

## Batch calibration

**Settings > Calibrate Probes > All probes** runs every plugged-in probe through the same stages. Unplugged probes are skipped.

The screen lists each probe with its state:

| State | Meaning |
|---|---|
| waiting | Not yet settled in this stage |
| settling | Readings are being collected |
| stored | Point captured and saved to NVS |
| refused | Point outside the limits. The screen shows the reading |
| skipped | Stage ended before this probe settled |
| unplugged | No probe in the jack |

### Stage 1: ice (optional)

Each probe settles in the slurry. Press **Press to skip** to end the stage early. Probes not yet settled are skipped, and no ice point is saved for them.

### Stage 2: boil reference

The encoder sets the reference, between 185 and 215 F, starting at 212. Set it to the reading on your reference thermometer in the rolling boil. Press to start the boil stage.

### Stage 3: boil

Each probe settles in the boil. Press **Press: skip unfinished** to end the stage early. Probes not yet settled are skipped, and no boil point is saved for them.

### Stage 4: review

The review screen shows one line per plugged-in probe:

```
PIT   both g1.009 -3.9F
```

- `both`: ice and boil points were both stored and used.
- `ice` or `boil`: only one point exists, so the gain is 1.0. Check why the other point is missing before saving.
- `out of range`: the gain or offset breaks the limits. That probe is not saved.
- `too close`: the two points are too close together to fit a gain.
- `no points`: nothing is stored for that probe.

**Press** saves every probe that passes. **Hold** discards everything and returns to the Calibrate menu.

Nothing reaches the live calibration until you press on the review screen. Stored points are kept either way.

### Aborting a batch

Hold returns you to the Calibrate menu from any batch screen. Points already stored in that run are kept.

![Probe calibration](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_cal_pair.jpg)



---

## Single-probe calibration

From **Settings > Calibrate Probes**, select one probe and press. The flow is ice, then boil, then a result screen. Press to save, or hold to cancel. The settling rules are the same as the batch.

---

## Resetting

- **Double-press a probe** in the Calibrate menu. Its gain and offset return to 1.0 and 0.0, and its stored ice and boil points are deleted.
- **Double-press All probes.** The same reset applies to all four probes.

Use reset when a probe is replaced, or when you want to start a probe again from the factory curve.

---

## Reference voltage (rail)

The thermistor dividers are biased from the +5 V rail, so the rail voltage enters every temperature calculation. The firmware reads the rail from the INA226, which sits on the load side of the shunt and so follows the rail that feeds the thermistors.

`calShow` shows two values:

```
RAIL  = 5.0800 V used   stored = 5.0000 V
```

- **used:** the live INA226 reading. The temperature calculations use this.
- **stored:** the fallback set with `railV`. It is used only when the live reading is not available.

---

## Serial commands

The serial terminal works over USB and BLE. It echoes what you type.

| Command | Action |
|---|---|
| `help` | Show the command list |
| `calShow` | Show the live rail, the stored fallback, and each probe's gain and offset |
| `calPoints` | Show each probe's stored ice and boil points |
| `calLog on [probe]` | Print one line per second for the named probe, or all probes if none is named |
| `calLog off` | Stop logging |
| `calLog status` | Show which probes are logging |
| `calReset [probe]` | Reset one probe, or all probes if none is named |
| `cal <probe> <gain> <offset>` | Set one probe directly, e.g. `cal MEAT1 1.0526 -5.47` |
| `railV <volts>` | Set the fallback rail voltage, e.g. `railV 5.09` |

`calLog` is off at every boot. Each line looks like this:

```
CAL MEAT1 vadc=1.47661 rail=5.0925 tempF=206.00 cal=210.1 t=1234567
```

- `tempF` is the factory-curve reading.
- `cal` is the calibrated value, the same value the display shows.

Probe names are not case-sensitive. Other command words are.

---

## Probe identification

The firmware cannot tell one thermistor from another. It only sees the jack, so calibration is stored against the jack name:

| Jack | Name | Probe |
|---|---|---|
| 1 | PIT | Pit probe |
| 2 | MEAT1 | Meat probe 1 |
| 3 | MEAT2 | Meat probe 2 |
| 4 | MEAT3 | Meat probe 3 |

If probes are swapped between jacks, the calibration follows the jack, so recalibrate after any swap. Probe tag 3D print files are in `Enclosure/print_files/zip_probe_labels`.

---

## Checking a calibration

1. **Saved values.** Run `calShow` and compare the gain and offset with the review screen. `calShow` shows more decimal places, so boundary values are easier to confirm there.
2. **Points kept.** Run `calPoints`. Each probe should have an ice line and a boil line.
3. **Reboot.** Unplug the power bank, reconnect, and run `calShow`. The values should be unchanged.
4. **Live reading.** Put a probe and the reference thermometer in the same hot spot. The display should agree within 1 to 2 F. `calLog on <probe>` shows the displayed value in the `cal=` column.

A probe that agrees in ice can still disagree in the boil. Check the boil against the reference as well.

---

## Troubleshooting

- **Ice point refused.** The bath is outside 28 to 36 F. Make fresh slurry, stir it, and wait two minutes before starting.
- **Boil point refused.** Check the reference first, then the probe position, then the boil itself. The probe must be fully in a rolling boil, clear of the sides and bottom.
- **Reading jumps during capture.** Check the plug is fully seated. A partly seated plug drifts in resistance. Run `calLog on <probe>` and watch `vadc`. A sudden change shows the fault.
- **Probe reads low in the boil but correctly in ice.** This is the pattern a gain correction fixes. Older probes can drift this way with thermal use. If one probe is far from the others, check its plug and cable before recalibrating.
- **Stored points look wrong.** Run `calPoints`. Reset the probe to clear its points, then run the batch again.

---

## Accuracy

| Condition | Typical result |
|---|---|
| Uncalibrated | Several degrees, depending on the probe |
| Calibrated | Within about 1 F of the reference at ice and boil |

A calibration can only be as good as the reference used to make it. Cooking tolerance is 2 to 5 F, and brisket done-ness is judged by feel, which varies by about 10 F between cuts. A result within 1 to 2 F is good enough for cooking.

Stored points are measured against the factory curve. If a future firmware changes that curve, recapture the points.

---

## Notes

- **No boot prompt.** Stored points do not change any live reading until you save a calibration on the review screen, so there is no decision to make at boot.
- **Ice is optional.** Without ice, the boil gives an offset with gain 1.0. That corrects a simple offset, but not a change in curve shape. Most cooking happens between 150 and 250 F, and the boil point covers most of that range.
- **Periodic boil check.** Repeat the boil stage every few cooks to correct for probe drift, especially for older probes. A batch takes a few minutes.