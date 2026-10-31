# cloudSmoker Ver2 — Probe Calibration Procedure

## Overview

Up to now, the design process focused on the analog subcircuit front-end signal chain to optimise measurement utility and accuracy.  This done, the final measurement accuracy now becomes dependent on the individual probe manufacturing variation and tolerances. 

These errors can be reduced, if desired, by implementing a probe calibration procedure where the cloudSmoker user can enter and store in firmware, probe-specific calibration factors to further correct out any manufacturing measurement variation. 

This section describes a lightweight calibration procedure for thermistor probes used in **cloudSmoker2**.

The approach applies a simple **2-point linear calibration** on top of the existing Steinhart–Hart calculation to remove probe-to-probe variation while keeping implementation and user workflow simple.

---

## Design Goals

- Remove probe-to-probe variation  
- Improve accuracy across the 0–100°C range  
- Keep firmware simple  
- Avoid complex calibration workflows  

---

## Calibration Model

The existing Steinhart–Hart calculation is retained.

A linear correction is applied:

```
T_corrected = a * T_measured + b
```

Where:

- `a` = gain correction  
- `b` = offset correction  

Once measured, these values are entered in the firmware setup and stored **per probe**.  Consequently, it becomes important to tag probes as these values are unique to each probe.  

If the user does not wish to calibrate the specific probes, the initial calibration firmware assumption (a=1 and b=0) makes this calibration calculation null. 

---

# Calibration Procedure

## Required Equipment

- Crushed ice + water (ice bath)  
- Boiling water (~100°C reference)  
- Container for immersion  
- Stirring implement  
- Timer or stable reading observation  
- some method to tag (suggest coloured tube or tag near plug) and identify each probe as the calibration factors are unique to that probe

---

## Calibration Procedure

### Step 1 — Ice Bath (~0°C)

1. Fill a container with crushed ice and a small amount of water  
2. Stir to create a uniform slurry  
3. Insert probe tip (avoid touching container walls)  
4. Wait for temperature to stabilise  
5. Record:

```
T_measured_1
```

Set:

```
T_true_1 = 0°C
```

---

### Step 2 — Boiling Water (~100°C)

1. Bring water to a rolling boil  
2. Insert probe (avoid contact with pot)  
3. Ensure good convection (bubbling water)  
4. Wait for temperature to stabilise  
5. Record:

```
T_measured_2
```

Set:

```
T_true_2 = 100°C
```

> Note: Optional altitude correction can be applied but is not critical for this application.


You may want to take six measurements 15 seconds apart and average results.

---

## Coefficient Calculation

```
a = (T_true_2 - T_true_1) / (T_measured_2 - T_measured_1)

b = T_true_1 - (a * T_measured_1)
```

---

## Example

Measured values:

| Condition      | Measured Temp |
|----------------|--------------|
| Ice bath       | 2.0°C        |
| Boiling water  | 97.0°C       |

Calculation:

```
a = 100 / (97 - 2) = 1.0526
b = 0 - (1.0526 * 2) = -2.105
```

---

## Firmware Implementation

### Data Structure

```c
struct Calibration {
    float gain;   // a
    float offset; // b
};
```

### Apply Correction

```c
float T_corrected = cal.gain * T_measured + cal.offset;
```

---

## Storage

- Store calibration **per probe (not per channel)**  
- Recommended: ESP32 NVS storage  

---

## Probe Identification

To maintain calibration integrity:

### Recommended Approach

- Physically label probes (e.g. `Meat1`, `Pit`, `Spare`)  
- Store calibration per probe identity  
- Assign probe → channel in UI  

---

## Optional: Single-Point Calibration

For a simplified workflow:

- Perform only the ice bath step  
- Assume:

```
a = 1
b = offset correction
```

This provides most of the benefit with minimal effort.

---

## Practical Tips

- Ensure probe tip is fully immersed  
- Avoid contact with container surfaces  
- Stir fluids to eliminate temperature gradients  
- Allow sufficient time for stabilisation  
- Repeat calibration if results are inconsistent  

---

## Expected Accuracy Improvement

| Condition         | Typical Accuracy |
|------------------|------------------|
| Uncalibrated     | ±1–3°C           |
| After calibration| ±0.3–0.5°C       |

---

## Summary

This calibration approach:

- Preserves existing thermistor modelling  
- Removes dominant real-world error (probe variation)  
- Requires minimal user effort  
- Integrates cleanly into firmware  

It represents the most effective accuracy improvement available without increasing hardware complexity.

# Probe calibration: entering factors

Each cloudSmoker2 probe can be calibrated with two numbers, a gain and an offset. The firmware applies them after the Steinhart-Hart calculation, in °F: