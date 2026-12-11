# cloudSmoker2: Start-Up Guide

This guide takes you from first power-on to a calibrated set of probes. Do the calibration before a cook, because calibration settings cannot be changed during a cook.

Each ice and boil point is saved as soon as it is captured, so an interrupted calibration keeps the points already captured.

---

## Before you start

You will need:

- A slurry of crushed ice and water, stirred and topped up with ice
- A medium to large pot of water on a steady rolling boil. Start the boil only after the ice stage is complete.
- A reference thermometer (ThermaPro or similar)
- All four probes, each in its tagged jack

---

## 1. Power on

1. Connect the power bank to cloudSmoker's USB-C port.
2. Wait for the splash screen, then the launch pad.
3. Turn the encoder, then double-press to enter **Settings**.

---

## 2. Start batch calibration

1. Go to **Settings > Calibrate Probes > All probes**. This calibrates all inserted probes.
2. You can abort at any time with a hold press. This returns you to the Calibrate menu.

---

## 3. Ice stage

1. Put all four probes in the slurry, clear of the sides and bottom.
2. Confirm the slurry reads a stable 32 °F on your reference thermometer.
3. The ice stage starts as soon as you select All probes. No press is needed.
4. Wait for the probes to settle. The stage has no timeout, so it runs until each probe is stored or refused.
5. Watch each line change from `settling` to `stored` as a stable reading is captured.
6. If a probe shows `refused`, the reading on its line shows why. A reading above 36 °F means the slurry is too warm. Make fresh slurry and run the batch again.
7. Press **Press to skip** once every plugged-in probe is stored or refused.

---

## 4. Boil reference

1. The screen shows **BOIL REFERENCE** and a temperature.
2. Read the boiling temperature on your reference thermometer, in the middle of the pot.
3. Turn the encoder to that reading. The range is 185 to 215 °F, and it stops at each end.
4. Press to set the reference and start the boil stage.

At sea level water boils at 212 °F. Look up the boiling temperature for your elevation.

---

## 5. Boil stage

1. Hold all four probes in the rolling boil, clear of the sides and bottom.
2. Wait until each line shows `stored`.
3. If a probe shows `refused`, check the reference, then the probe's position, then run the batch again. To redo only the boil, press skip at the ice stage. Probes already stored keep their earlier ice points.
4. Press **Press: skip unfinished** to end the stage early. Probes not yet settled are skipped.

---

## 6. Review and save

1. The review screen lists each probe with its mode, gain and offset.
2. Every probe should show `both`. Check the gain and offset against your expected values.
3. Press to save. Hold to discard everything and return to the menu.

---

## Routine checks

- **Before each cook:** no calibration is needed. Saved values persist.
- **Every few cooks:** repeat the boil stage for each probe, and compare with the reference thermometer.
- **After replacing a probe:** double-press that probe in the menu to clear its old calibration, then run the batch again.


![Probe calibration](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_cal_pair.jpg)


---



## Optional: serial terminal and advanced logging

cloudSmoker2 provides logging and commands over a serial connection. Connect in either of these ways:

- **USB-C to a laptop** with a serial terminal, such as the VS Code serial monitor.
- **Bluetooth to a BLE serial app** on your phone. Go to **Settings > BLE Serial > On**. Note the six-digit pairing code shown on that screen.

Once connected, type `help` for the list of commands.

## Troubleshooting

- **Check calibration values.** Run `calShow` over the serial terminal.
  - **used** is the live rail reading from the INA226. It should be close to 5.0 to 5.1 V.
  - **stored** is the fallback rail value. It is an approximation used only when the live reading is unavailable.
  - Gain and offset should match the review screen.
- **Check persistence.** Unplug the power bank, reconnect, and run `calShow` again. The values should be unchanged.
- **Check live readings.** Run `calLog on` to print readings once a second. Put one probe and the reference thermometer in the same hot spot. They should agree within 1 to 2 °F.

For more detail, see the probe calibration guide.