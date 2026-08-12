# Thermistor Front-End Design

## cloudSmoker1 (ver1)

### Background: Thermistor Design Evolution

In **cloudSmoker1**, the meat probe thermistor front-end was [deliberately optimised](V1-Design-Consideration_Thermistors-Module_optimisation) for a very specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

The probes used (Maverick ET-732 / ET-733) contain a **Semitec 105GT-2 thermistor** with a very high nominal resistance of **1 MΩ at 25°C** and a relatively high **β ≈ 4608 K**. That higher beta value means the resistance drops off more steeply with temperature than many common thermistors, which has a noticeable impact on how the divider behaves.

### Typical Probe Resistance

| Temperature | Resistance |
| :--- | :--- |
| $25^\circ\text{C}$ | $1,000\text{ k}\Omega$ |
| $54^\circ\text{C}$ | $\approx 240\text{ k}\Omega$ |
| $70^\circ\text{C}$ | $\approx 120\text{ k}\Omega$ |
| $95^\circ\text{C}$ | $\approx 50\text{ k}\Omega$ |

The wide range indicates that the choice of **bias resistor** ($R_{bias}$) is going to dominate how the system behaves.

---

## Ver1 Design Approach

For the meat probe in cloudSmoker1, a **$9.09\text{ k}\Omega$ (1%)** bias resistor was selected.

This was an [intentional design decision](https://github.com/cwgstreet/cloudSmoker/wiki/V1-Design-Consideration_Thermistors-Module_optimisation).  In hindsight, it resulted in performance trade-offs that were not recognised at the time of Ver1 development.

### Ver1 Design Intent

The goal was to maximise sensitivity right where it mattered most:

- Maximise $dV/dT$ near $\approx 95^\circ\text{C}$  
- Stretch the voltage response in the “brisket done” region (95 degC / 203 degF) 
- Accept measurement compression elsewhere as a trade-off  

The pit probe, by contrast, used a **$75\text{ k}\Omega$** resistor, which produced a much more balanced response simply because it was closer to the thermistor resistance at the intended pit operating temperature range.


---

## Ver1 Behaviour

With such a low bias resistor relative to the thermistor, the divider output inadvertently sits very close to the supply rail for most of the cook.

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 3.27\text{V}$ |
| $54^\circ\text{C}$ | $\approx 3.20\text{V}$ |
| $95^\circ\text{C}$ | $\approx 2.80\text{V}$ |

In practice, that means the entire cooking range is compressed into roughly **$0.5\text{V}$** of ADC range.

Consequently, excellent sensitivity is achieved near 95°C target range (brisket done temp) — but below about 60°C, the signal becomes highly compressed.

---

## cloudSmoker1 Strengths & Limitations

### Strengths

Ver1 design provides:

- Very stable and sensitive at brisket finishing temperatures  
- Simple and robust analog design  
- Low output impedance, which is easy for the ADC to sample  

### Limitations 

The design limitations only became obvious when the system was used more broadly:

- Resolution at lower temperatures ($50\text{--}60^\circ\text{C}$) is poor  
- The ADC range is heavily underutilised  
- Operating close to the supply rail increases sensitivity to noise and reference variation  
- The behaviour is strongly skewed toward a narrow temperature band  

This means the measurement effectiveness is much poorer for meats with lower finishing cooking temperatures (such as beef roast with a "done temperature" of 54°C). 

---

## cloudSmoker2
### Ver2 Design Goals

For cloudSmoker2, the design goal shifts from a single-case optimisation to a more general-purpose measurement system:

1. Support a wider cooking range (~50°C to 95°C)  
2. Improve resolution at lower temperatures  
3. Make better use of the full ADC dynamic range  
4. Keep the analog front-end simple and predictable  


### Revised Bias Resistor Strategy

A useful rule of thumb for thermistor dividers is: _**Maximum sensitivity occurs when the bias resistor is approximately equal to the thermistor resistance at the temperature of interest.**_

Instead of optimising for a single temperature, Ver2 aims to balance performance across the full cooking range.

With the [thermistor datasheet](https://github.com/cwgstreet/cloudSmoker/blob/main/Hardware/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf) (β = 4608) curve, the thermistor resistance over the cooking range varies like this:

- ~300 kΩ at 50°C  
- ~120 kΩ at 70°C  
- ~50 kΩ at 95°C  

That places the midpoint of interest (around $65\text{--}70^\circ\text{C}$) at roughly: **$R_{thermistor} \approx 120\text{ k}\Omega$**


### cloudSmoker2 Bias Resistor Selection

Based on that, the revised bias resistor recommendation is:

- **Selected:** $120\text{ k}\Omega$ (0.1%)  
- **Acceptable Range:** $100\text{ k}\Omega$ to $150\text{ k}\

---

### cloudSmoker2 Behaviour

With a **120 kΩ** precision bias resistor and a **5.0V ADC reference**, the voltage distribution is much more balanced across the cooking temperature range.

| Temperature | Thermistor Voltage |
| :--- | :---: |
| **25°C** | **≈ 4.46 V** |
| **54°C** | **≈ 3.40 V** |
| **70°C** | **≈ 2.62 V** |
| **95°C** | **≈ 1.53 V** |

This provides approximately **2.93 V of usable signal swing** (4.46 V → 1.53 V), compared with roughly **0.5 V** in cloudSmoker1. The larger voltage span significantly improves effective ADC resolution and reduces temperature quantization error.

---

## Voltage vs Temperature (cloudSmoker2)

| Temperature (°C) | Thermistor Resistance (kΩ) | Voltage (V) |
|-----------------:|---------------------------:|------------:|
| 25 | 1000 | 4.46 |
| 40 | 477 | 3.99 |
| 54 | 254 | 3.40 |
| 70 | 132 | 2.62 |
| 85 | 75 | 1.92 |
| 95 | 53 | 1.53 |

### Approximate Response Curve

```text
Voltage (V)

5.0 ┤
4.5 ┤ *
4.0 ┤    *
3.5 ┤         *
3.0 ┤
2.5 ┤               *
2.0 ┤                     *
1.5 ┤                           *
1.0 ┤
    └──────────────────────────────────────
      25    40    54    70    85    95   Temperature (°C)
```


---

## cloudSmoker2 vs cloudSmoker1 Comparison

Improvement over Ver1:

- The signal now spans a much larger portion of the ADC range  
- The slope is reasonably consistent across the cooking range  
- Lower temperatures are no longer compressed near the rail  
- High-temperature performance remains strong, just less artificially amplified  

Feature | Ver1 (9k) | Ver2 (~120k)
-- | -- | --
25°C resolution | ❌ very poor | ✅ good
54°C resolution | ⚠️ mediocre | ✅ strong
95°C resolution | ✅ excellent | ✅ good
ADC utilisation | ❌ poor | ✅ high
robustness | ⚠️ moderate | ✅ better



| <img width="700" src="https://github.com/cwgstreet/cloudSmoker/blob/226bc7703ad1b60892b3955b25df5ef708e3e787/Images/Ver2-vs-Ver1-voltage-temp-comparison.png">|
| :---: |
| Voltage vs Temperature Comparison between cloudSmoker Versions with Different Bias Resistor Selection (3V3 ref voltage) |

