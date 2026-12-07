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
|---