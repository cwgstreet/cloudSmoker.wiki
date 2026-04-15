# Thermistor Front-End Design

## Background: Ver1 to Ver2 Evolution
In **cloudSmoker Ver1**, the "meat probe" thermistor front-end was [deliberately optimised](V1-Design-Consideration_Thermistors-Module_optimisation) for a specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

The probes used (**Maverick ET-732 / ET-733**) contain a **Semitec 103GT-2** thermistor with a nominal resistance of **1 MΩ at 25°C**. This is significantly higher than the more common 10k or 100k thermistors, and this high impedance has a strong influence on the analog design.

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




