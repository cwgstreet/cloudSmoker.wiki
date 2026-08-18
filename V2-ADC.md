
# ADC

## Overview

cloudSmoker1 used an ADS1015 12-bit I2C ADC. It worked adequately, but the combination of the high-impedance 1 MΩ thermistors and the selected bias resistors did not make particularly good use of the full ADC input range.

CloudSmoker2 design addresses this with:

- further optimising thermistor bias resistor selection
- A higher resolution ADS1115 ADC
- Use of the ADS1115 programmable gain amplifier (PGA)
- Retaining the same basic analog filtering and oversampling approach used in cloudSmoker1

Both versions power the ADC from the **5V rail**, which also provides a secondary benefit of enhancing resolution.  

---

## cloudSmoker1

### cloudSmoker1 ADC implementation 

cloudSmoker1 used a 12 bit ADS1015 ADC powered from the 5V rail.  As discussed in previous sections, cloudSmoker1 implemented different bias resistors optimised for each of the two thermistor channels:

| Probe | Bias resistor |
| ----- | ------------- |
| PIT | 9.09 kΩ |
| MEAT | 75 kΩ |

The resistor values were selected for the original cloudSmoker1 implementation, but the 9.09 kΩ pit resistor in particular resulted in a relatively small voltage change over the useful pit-temperature range.

The ADC therefore used only part of its available input range.

### Filtering and Oversampling

cloudSmoker1 also employed several techniques to improve the temperature readings, including:

- Analog input low-pass filtering at approximately 16 Hz 
- Oversampling
- Median filtering

While these worked well in practice, they cannot recover resolution that is not present in the ADC measurement.

---

## cloudSmoker2

### Design Goals

The Ver2 ADC design is intended to improve the measurement chain without making it unnecessarily complicated.

The main goals were:

- Increase ADC resolution
- Make better use of the available ADC input range
- Select a bias resistor better suited to the 1 MΩ thermistors and optimised over full cook temperature range, not just "done" temperature as implemented in Ver1
- Allow the ADC gain to be adjusted for different parts of the thermistor curve
- Retain I2C for simple connection to the ESP32

### ADC Selection

cloudSmoker2 uses an ADS1115 16-bit I2C ADC.

| Feature | ADS1015 | ADS1115 |
| ------- | ------- | ------- |
| Resolution | 12-bit | 16-bit |
| ADC supply | 5 V | 5 V |
| Interface | I2C | I2C |
| PGA | *Yes | Yes |

_*note ADS1015 PGA capabilities available not implemented in cloudSmoker1_

The nominal ADC step size is best determined by the selected PGA range, rather than simply by the ADC supply voltage.

For example, the ADS1115 has the following nominal full-scale ranges:

| PGA setting | Full-scale range | LSB |
| ----------- | ---------------- | --- |
| ±6.144 V | 12.288 V | 187.5 µV |
| ±4.096 V | 8.192 V | 125 µV |
| ±2.048 V | 4.096 V | 62.5 µV |
| ±1.024 V | 2.048 V | 31.25 µV |
| ±0.512 V | 1.024 V | 15.625 µV |
| ±0.256 V | 0.512 V | 7.8125 µV |

The ±6.144 V range is a nominal ADC range; with a 5 V supply the actual input voltage must still remain within the ADC supply rails.

The important point is that **ADC resolution is determined by the selected PGA range, not by assuming a 0–3.3 or 5V ADC input range**.

---

## Bias Resistor

cloudSmoker2 design standardised on a single **120 kΩ precision bias resistor** value with the 1 MΩ, β ≈ 4608 K thermistors.

This is a substantial change from the Ver1 values:

| Version | Probe | Bias resistor |
| ------- | ----- | ------------- |
| cloudSmoker1 | PIT | 9.09 kΩ |
| cloudSmoker1 | MEAT | 75 kΩ |
| cloudSmoker2 | 4 Thermistor channels | 120 kΩ |

The higher resistance provides a much larger voltage swing from the thermistor over the useful temperature range.

The optimum value is not simply the largest possible resistor. The thermistor resistance changes by a large amount with temperature, so the voltage sensitivity of the divider also changes across the operating range.

The 120 kΩ value is a compromise between:

- Voltage sensitivity
- ADC input range
- Thermistor operating range
- Self-heating
- ADC/source impedance considerations

---
## ADC Voltage

The cloudSmoker2 design has both dual 3V3 and 5V power rails available but powering the ADC with the 5V rail provides increased measurement resolution (greater mv/ADC reading).  The trade off is that the ADS1115 I2C signals must be voltage level shifted before reaching the 5V intolerant ESP32 microcontroller.

Using an unified 120 kΩ hardware layout running on a **5.0V system rail**, the voltage division behaves well across the ADC inputs:

$$\text{V}_{out} = 5.0\text{V} \times \left( \frac{R_{ntc}}{R_{bias} + R_{ntc}} \right)$$

| Temperature | $R_{ntc}$ Value | $V_{out}$ (5.0V ADC Rail) |
| :---: | :---: | :---: |
| **25°C** | 1,000 kΩ | ~4.46 V |
| **54°C** | 240 kΩ | ~3.33 V |
| **70°C** | 120 kΩ | ~2.50 V |
| **95°C** | 50 kΩ | ~1.47 V |
| **130°C** | 25 kΩ | ~0.86 V |

### Performance Improvements
* **Dynamic Range Maximization:** the device now utilises a larger **~2.5V swing** across the active cooking range, compared to the cramped fractions of a volt seen in V1's worst-case profiles.
* **Hardware Harmonization:** All analog channels on the PCB are completely identical. Any probe jack can handle a pit or meat probe interchangeably, with scaling handled cleanly and uniformly by the core firmware.

---

## PGA

The ADS1115 includes a programmable gain amplifier which allows the ADC full-scale range to be selected in firmware.

This is useful because the thermistor divider does not have constant sensitivity over its temperature range; eg the classic thermistor response S-curve. At some temperatures a small change in temperature produces a relatively large voltage change, while at others the voltage change is much smaller.

Using the PGA allows the ADC range to be reduced where appropriate, increasing the number of ADC counts available for a given voltage change.

The PGA therefore provides another way of matching the ADC to the thermistor rather than relying solely on the bias resistor.

### Considerations

Gain switching adds some firmware complexity.

The selected gain must also provide sufficient headroom for the measured voltage. The ADC must never be driven outside its valid input range.

For this reason, PGA selection will be based on the expected thermistor voltage at each measurement point rather than simply selecting the highest available gain.

### Design Decision

The PGA will be used in cloudSmoker2.

The combination of:

- 120 kΩ bias resistors
- 16-bit ADS1115 conversion
- Appropriate PGA selection
- Oversampling and filtering

provides substantially more measurement resolution than the Ver1 arrangement.

---

## Channel Configuration

Each ADS1115 provides four single-ended input channels.

The current design uses:

- AIN0 — PIT
- AIN1 — MEAT1
- AIN2 — MEAT2
- AIN3 — MEAT3

This avoids multiplexing the thermistors through an external analog multiplexer.

---

## Filtering Strategy

The basic filtering approach from Ver1 is retained.

### Analog filtering

Each thermistor input uses an RC low-pass filter:

- R = 10 kΩ
- C = 1 µF
- Cutoff ≈ 16 Hz

The goal is to remove ~230V mains hum as the high impedance 1 MΩ (1x10E6 ohms) thermistor combined with a long 1.83m cable acts like an antenna. 

### Digital processing

The firmware also uses:

- Oversampling
- Median filtering

The ADS1115 provides its own internal conversion filtering as part of its delta-sigma architecture.

The purpose of the filtering is primarily to reduce noise and short-term fluctuations. It is not intended to compensate for inadequate ADC resolution.

With the Ver2 ADC, bias resistor and PGA selection, ADC quantisation should no longer be the dominant limitation in the temperature measurement.

The remaining limitations are more likely to come from:

- Thermistor characteristics
- Bias resistor selection
- ADC/source impedance
- Analog noise
- Thermistor and cable construction
- Calibration accuracy

---

## Summary

The move from the ADS1015 to the ADS1115 is only part of the Ver2 improvement.

The more important change is improved treatment of the thermistor, bias resistor and ADC as a single measurement system.

cloudSmoker1 used:

- 12-bit ADS1015
- 9.09 kΩ bias resistor for the PIT channel
- 75 kΩ bias resistor for the MEAT channel
- 5 V ADC supply
- Filtering and oversampling

cloudSmoker2 uses:

- 16-bit ADS1115
- 120 kΩ bias resistors
- 5 V ADC supply
- Programmable gain
- Filtering and oversampling

The higher-resolution ADC provides more available counts, while the 120 kΩ bias resistor and PGA allow those counts to be used more effectively across the thermistor's operating range.

---

## ADC Pinout

Pinout for U6 (ADS1115IRUGR):

| Pin number | Pin name | Pin net |
| :--------: | -------- | ------- |
| 10 | SCL | I2C_SCL_5V |
| 9 | SDA | I2C_SDA_5V |
| 8 | VDD | +5V |
| 7 | AIN3 | MEAT3 |
| 6 | AIN2 | MEAT2 |
| 5 | AIN1 | MEAT1 |
| 4 | AIN0 | PIT |
| 3 | GND | GND |
| 2 | ALERT/RDY | NC |
| 1 | ADDR | GND |

