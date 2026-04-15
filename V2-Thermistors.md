# Thermistor Front-End Design

## Background: Ver1 to Ver2 Evolution
In **cloudSmoker Ver1**, the "meat probe" thermistor front-end was designed with a specific goal: maximize measurement sensitivity at the target "done" temperature for a brisket, approximately **95°C (203°F)**.  The system uses **Maverick ET-732 / ET-733** probes, which contain a **Semitec 103GT-2** thermistor with a nominal resistance (R25) of $1\text{ M}\Omega$ at $25^\circ\text{C}$. This high impedance significantly influences the   analog design.

### Typical Probe Resistance
| Temperature | Resistance |
| :--- | :--- |
| $25^\circ\text{C}$ | $1,000\text{ k}\Omega$ |
| $54^\circ\text{C}$ | $\approx 250\text{--}300\text{ k}\Omega$ |
| $70^\circ\text{C}$ | $\approx 140\text{ k}\Omega$ |
| $95^\circ\text{C}$ | $\approx 60\text{--}80\text{ k}\Omega$ |

This wide range means the choice of **bias resistor** ($R_{bias}$) has a massive impact on measurement behavior.

---

## Ver1 Design Approach
For the meat probe in Ver1, a **$9.09\text{ k}\Omega$ (1%)** bias resistor was selected. 

### The Intent
* **Maximize $dV/dT$:** To maximize the rate of change of voltage with temperature near the brisket finishing temperature of $\approx 95^\circ\text{C}$.
* **High-End Bias:** The design unintentionally strongly favors the high-temperature end of the curve.
* **Pit Probe:** Used a $75\text{ k}\Omega$ (1%) resistor for a more balanced behavior at typical ambient pit temperatures.

### Observed Behavior in Ver1
The low bias resistor results in a voltage output heavily compressed near the supply rail.

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 3.27\text{V}$ |
| $54^\circ\text{C}$ | $\approx 3.20\text{V}$ |
| $95^\circ\text{C}$ | $\approx 2.80\text{V}$ |

Consequentially, the entire cooking range is compressed into roughly **$0.5\text{V}$** of ADC range. Sensitivity is very low at ambient temperatures but high near $95^\circ\text{C}$.

---

## Strengths & Limitations

### Strengths of Ver1
* **Targeted Sensitivity:** Excellent stability near brisket finishing temperatures.
* **Robust Design:** Simple analog front-end.
* **Low Impedance:** Good ADC drive characteristics.

### Limitations Identified
* **Poor Generalization:** Low resolution at lower temperatures (e.g., $50\text{--}60^\circ\text{C}$ for steak).
* **ADC Underutilization:** Limited use of the full ADC dynamic range.
* **Noise Sensitivity:** Operating close to the supply rail increases sensitivity to noise and reference variation.

---

## Ver2 Design Goals
For Ver2, the design goals have shifted toward a more versatile system:
1. **Wider Range:** Support cooking targets from $\approx 50^\circ\text{C}$ to $95^\circ\text{C}$.
2. **Improved Resolution:** Better stability at lower temperatures.
3. **Dynamic Range:** Make better use of the ADC's available bits.
4. **Simplicity:** Maintain a robust analog front-end.

---

## Revised Bias Resistor Strategy
A key design principle for thermistor dividers is:
> **Maximum sensitivity occurs when the bias resistor is approximately equal to the thermistor resistance at the temperature of interest.**

Ver2 aims to optimize across the entire range ($50^\circ\text{C}$ to $95^\circ\text{C}$), placing the midpoint of interest around $60\text{--}70^\circ\text{C}$, where the thermistor is approximately $150\text{ k}\Omega$.

### Ver2 Recommended Bias
* **Recommended:** $150\text{ k}\Omega$ (0.1%)
* **Acceptable Range:** $120\text{ k}\Omega$ to $180\text{ k}\Omega$

---

## Resulting Behavior (Ver2)
With a **$150\text{ k}\Omega$** bias resistor, the voltage distribution becomes much more balanced:

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 2.6\text{V}$ |
| $54^\circ\text{C}$ | $\approx 1.7\text{V}$ |
| $95^\circ\text{C}$ | $\approx 0.9\text{V}$ |

### Improvements
* **Usable Range:** Provides $\approx 1.7\text{V}$ of usable range (compared to $0.5\text{V}$ in Ver1).
* **Uniform Sensitivity:** Good at low temperatures, strong through mid-range, and still adequate at high temperatures.
---

----
# Thermistor Front-End Design – Ver1 to Ver2 Evolution

## Background

In cloudSmoker Ver1, the thermistor front-end was deliberately optimised for a specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

The probes used (Maverick ET-732 / ET-733) contain a Semitec 103GT-2 thermistor with a nominal resistance of **1 MΩ at 25°C**. This is significantly higher than the more common 10k or 100k thermistors, and it has a strong influence on the analog design.

Approximate resistance values:

| Temperature | Resistance |
|------------|-----------|
| 25°C | 1,000 kΩ |
| 54°C | ~250–300 kΩ |
| 70°C | ~140 kΩ |
| 95°C | ~60–80 kΩ |

The wide resistance range and high impedance make the bias resistor selection critical.


# Thermistor Front-End Design – Ver1 to Ver2 Evolution

## Background

In cloudSmoker Ver1, the thermistor front-end was deliberately optimised for a specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

The probes used (Maverick ET-732 / ET-733) contain a Semitec 103GT-2 thermistor with a nominal resistance of **1 MΩ at 25°C**. This is significantly higher than the more common 10k or 100k thermistors, and it has a strong influence on the analog design.

Approximate resistance values:

| Temperature | Resistance |
|------------|-----------|
| 25°C | 1,000 kΩ |
| 54°C | ~250–300 kΩ |
| 70°C | ~140 kΩ |
| 95°C | ~60–80 kΩ |

The wide resistance range and high impedance make the bias resistor selection critical.

---

## Ver1 Design

### Bias Resistor Selection

| Probe | Bias Resistor | Intent |
|------|-------------|--------|
| Meat probe | 9.09 kΩ (1%) | Maximise sensitivity at ~95°C |
| Pit probe | 75 kΩ (1%) | More balanced response |

The meat probe bias resistor is intentionally much smaller than the thermistor resistance over most of the operating range.

---

### Design Intent

The Ver1 approach was to maximise **dV/dT (voltage change per degree)** at the brisket finishing temperature.

This works by effectively “stretching” the voltage response near 95°C, at the expense of compressing the rest of the curve.

---

## Ver1 Behaviour

### Voltage Output (Meat Probe)

| Temperature | Voltage |
|------------|--------|
| 25°C | ~3.27V |
| 54°C | ~3.20V |
| 95°C | ~2.80V |

Only ~0.5V of the ADC range is used across the full cooking range.

---

### Sensitivity Profile

| Temperature | Sensitivity |
|------------|------------|
| 25°C | ~2–3 mV/°C |
| 54°C | ~5–8 mV/°C |
| 95°C | ~20–25 mV/°C |

---

### Observations

- Very strong sensitivity near 95°C  
- Poor resolution at lower temperatures  
- Heavy compression near the supply rail  
- Inefficient use of ADC dynamic range  

The pit probe (75 kΩ) behaves much more like a balanced design and provides a useful reference point.

---

## Ver2 Design Goals

For Ver2, the design goals are broader:

- Support a wider range of cooking targets (~50°C to 95°C)  
- Improve low and mid-temperature resolution  
- Make better use of ADC range  
- Keep the analog design simple and robust  

---

## Bias Resistor Strategy

A useful rule of thumb for thermistor dividers:

> Maximum sensitivity occurs when  
> R_bias ≈ R_thermistor at the temperature of interest

---

### Design Shift

| Ver1 | Ver2 |
|------|------|
| Optimised at a single temperature | Optimised across a range |
| Peak sensitivity at ~95°C | Balanced performance 50–95°C |

---

## Candidate Resistors

| Value | Behaviour |
|------|----------|
| 9 kΩ | Highly compressed, high-temp focused |
| 75 kΩ | Moderately balanced |
| 120 kΩ | Strong mid/high performance |
| 150 kΩ | Best overall balance |
| 180 kΩ | Slight low-temp bias |
| 220 kΩ | Too low-temp biased |

---

## Ver2 Recommendation

**150 kΩ (0.1%)**

Acceptable range: **120 kΩ – 180 kΩ**

This aligns with the thermistor resistance around ~60–70°C, which sits near the middle of the cooking range.

---

## Ver2 Behaviour

### Voltage Distribution

| Temperature | Voltage |
|------------|--------|
| 25°C | ~2.6V |
| 54°C | ~1.7V |
| 95°C | ~0.9V |

This gives ~1.7V usable range (compared to ~0.5V in Ver1).

---

### Sensitivity

| Temperature | Sensitivity |
|------------|------------|
| 25°C | ~10–12 mV/°C |
| 54°C | ~18–22 mV/°C |
| 95°C | ~12–15 mV/°C |

Much more uniform across the full range.

---

## ADC Changes

### Ver1

- ADS1015 (12-bit)  
- ~0.8 mV resolution  
- Limited resolution in compressed regions  

---

### Ver2

- ADS1115 (16-bit)  
- ~0.125 mV resolution  
- Optional PGA support  

---

### Practical Impact

| Design | Counts per °C (low temp) |
|--------|--------------------------|
| Ver1 | ~5–10 |
| Ver2 | ~40–80 |
| Ver2 + PGA | ~100–300 |

---

## Filtering

Ver1 already implemented:

- ~16 Hz analog low-pass filter  
- Oversampling  
- Median filtering  

This approach is retained in Ver2.

The analog filter remains useful for suppressing noise from probe leads, even with the ADS1115’s internal filtering.

---

## Alternative Considered: Dual Bias Resistors

A design using two selectable bias resistors (low-temp and high-temp optimised) was considered.

While this could be selected at cook setup (based on MEAT_DONE), it was rejected due to:

- Added analog complexity  
- Leakage and parasitic effects  
- Increased calibration complexity  
- Limited real-world benefit  

---

## Key Insight

At this point, the system is no longer limited by ADC resolution.

Accuracy is dominated by:

- Thermistor characteristics  
- Bias resistor selection  
- Overall analog design quality  

---

## Conclusion

The Ver1 design was a deliberate and effective optimisation for a specific use case.

Ver2 moves toward a more general-purpose approach:

- Balanced bias resistor (~150 kΩ)  
- Higher resolution ADC (ADS1115)  
- Retained filtering strategy  

This results in:

- Better ADC utilisation  
- Improved performance across all cooking temperatures  
- A simpler and more robust overall design  

In short, Ver2 shifts from a **single-point optimisation** to a **range-optimised measurement system**.