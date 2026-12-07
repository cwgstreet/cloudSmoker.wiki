# cloudSmoker2: Start-Up Guide

This page takes you from first power-on to a calibrated set of probes. Do the calibration before a cook, as calibration settings cannot be altered during a cook.

Note that, once accepted, ice and boiling points are captured and persistently stored where, in the event the calibration process is interrupted, you will not loose your work.

---

## Before you start

You will need:

- A slurry of crushed ice and water, stirred and topped up with ice
- A medium to large pot of water on a steady rolling boil (wait until you complete the ice stage to start the boil)
- A reference thermometer (ThermaPro or similar)
- All four probes, each in its tagged jack

---

## 1. Power on

1. Connect the power bank to cloudSmoker's USB-C port. 
2. Wait for the splash screen, followed by the launch pad.  Turn encoder, then double press to enter **Settings**.
 
---

## 2. Start batch calibration

1. Go to **Settings > Calibrate Probes > All probes**.  This will batch calibrate all inserted probes.
2. Note that calibration can be aborted at any time by a hold press which will take you back to the calibration start.

---

## 3. Ice stage

1. Put all four probes in the slurry, clear of the sides and bottom.
2. Confirm ice bath temperature is a stable ~32 degF with your reference thermometer.
3. Press to start calibration.
4. Wait for the probes to settle; note the wizard will time out (abort) in two minutes if temperatures do not stabilise.
5. Watch each line change on screen from `settling` to `stored` as a stable temperature point is captured.
6. If a probe shows `refused`, read the reason on its line. Make fresh slurry and start again if the bath is too warm.
7. Press **Press to skip** once every plugged-in probe is stored or refused.

---

## 4. Boil reference

1. The screen shows **BOIL REFERENCE** and a temperature.
2. Read the boiling temperature on your reference thermometer, in the middle of the pot.
3. Turn the encoder to that reading. The range is 185 to 215 F, and it stops at each end.  
4. Press to set the reference and start the boil stage.

At sea level the boil is 212 F. Check online for the estimated boiling temperature at your elevation.

---

## 5. Boil stage

1. Hold all four probes in the rolling boil, clear of the sides and bottom.
2. Wait until each line shows `stored`.
3. If a probe shows `refused`, check the reference, then the probe's position, then repeat the boil.

---

## 6. Review and save

1. The review screen lists each probe with its mode, gain and offset.
2. Every probe should show `both`. Check the gain and offset against your expected values.
3. Press to save. Hold to discard everything and return to the menu.

---

## Routine checks

- **Before each cook:** no calibration needed. The saved values persist.
- **Every few cooks:** repeat the boil stage for each probe, and compare with the reference.
- **After replacing a probe:** double-press that probe in the menu to clear (reset) the old calibration factors, then run the batch again.


## Optional / Advanced

cloudSmoker2 features advanced logging and command capabilities over a connected serial terminal.  

To access the serial monitor features, cloudSmoker2 must either be (a) connected through the USB-C to a laptop with a serial terminal (I use VS-Code), or 2) Paired to BLE Serial app on your mobile device over Bluetooth.  Go to Settings > BLE Serial > On; also take note of the four digit pairing code on this screen

Once you have a connected Serial Monitor, type `help` to get a list of available commands.

Troubleshooting
  * Run `calShow` over the serial terminal to see calibration factors. 
     *  The **used** voltage value should be close to 5.0 to 5.1 V.  Used is generally measured by INA226 while stored is a system approximation.
     *  The gain and offset should match the review screen.
  * Power cycle the device: Unplug the power bank, reconnect, and run `calShow` again. The values should be unchanged.
  * Run `calLog on`: this will log measurements to the monitor 
       * Put one probe and the reference thermometer in the same hot spot. They should agree within 1 to 2 F.

For further troubleshooting, see the troubleshooting section of the calibration guide.

---