# Thermistor Front-End Design

## cloudSmoker1 (ver1)

### Background: Thermistor Design Evolution

In **cloudSmoker1**, the meat probe thermistor front-end was [deliberately optimised](V1-Design-Consideration_Thermistors-Module_optimisation) for a very specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

The probes used (Maverick ET-732 / ET-733) contain a **Semitec 105GT-2 thermistor** with a nominal resistance of **1 MΩ at 25°C** and a relatively high **β ≈ 4608 K**. That higher beta value means the resistance drops off more steeply with temperature than many common thermistors, which has a noticeable impact on how the divider behaves.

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

For the meat probe in Ver1, a **$9.09\text{ k}\Omega$ (1%)** bias resistor was selected.

This was an [intentional design decision](https://github.com/cwgstreet/cloudSmoker/wiki/V1-Design-Consideration_Thermistors-Module_optimisation).  In hindsight, it resulted in performance trade-offs that were not recognised at the time of Ver1 development.

### Ver1 Design Intent

The goal was to maximise sensitivity right where it mattered most:

- Maximise $dV/dT$ near $\approx 95^\circ\text{C}$  
- Stretch the voltage response in the “brisket done” region  
- Accept compression elsewhere as a trade-off  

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

Consequently, excellent sensitivity is achieved near 95°C target range (brisket done temp) — but below about 60°C, the signal is highly compressed.

---

## Strengths & Limitations

### Strengths of Ver1

Ver1 design provides:

- Very stable and sensitive at brisket finishing temperatures  
- Simple and robust analog design  
- Low output impedance, which is easy for the ADC to sample  

### Limitations Identified

The limitations only became obvious when the system is used more broadly:

- Resolution at lower temperatures ($50\text{--}60^\circ\text{C}$) is poor  
- The ADC range is heavily underutilised  
- Operating close to the supply rail increases sensitivity to noise and reference variation  
- The behaviour is strongly skewed toward a narrow temperature band  


This means the measurement effectiveness is much poorer for meats with lower finishing cooking temperatures (such as beef roast with a "done temperature" of 54°C). 

---

## cloudSmoker2
### Ver2 Design Goals

For cloudSmoker2, the design goal shifts from a single-use optimisation to a more general-purpose measurement system:

1. Support a wider cooking range (~50°C to 95°C)  
2. Improve resolution at lower temperatures  
3. Make better use of the full ADC dynamic range  
4. Keep the analog front-end simple and predictable  


### Revised Bias Resistor Strategy

A useful rule of thumb for thermistor dividers is: **Maximum sensitivity occurs when the bias resistor is approximately equal to the thermistor resistance at the temperature of interest.**

Instead of optimising for a single temperature, Ver2 aims to balance performance across the full cooking range.

With the [thermistor datasheet](https://github.com/cwgstreet/cloudSmoker/blob/main/Hardware/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf) (β = 4608) curve, the thermistor resistance over the cooking range varies like this:

- ~300 kΩ at 50°C  
- ~120 kΩ at 70°C  
- ~50 kΩ at 95°C  

That places the midpoint of interest (around $65\text{--}70^\circ\text{C}$) at roughly: **$R_{thermistor} \approx 120\text{ k}\Omega$**


### cloudSmoker2 Bias Resistor Selection

Based on that, the revised recommendation is:

- **Selected:** $120\text{ k}\Omega$ (0.1%)  
- **Acceptable Range:** $100\text{ k}\Omega$ to $150\text{ k}\Omega$  


---

### Resulting Behaviour (cloudSmoker2)

With a **$120\text{ k}\Omega$** bias resistor (3.3V system), the voltage distribution becomes much more balanced:

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 2.9\text{V}$ |
| $54^\circ\text{C}$ | $\approx 2.2\text{V}$ |
| $70^\circ\text{C}$ | $\approx 1.6\text{V}$ |
| $95^\circ\text{C}$ | $\approx 1.0\text{V}$ |

This gives close to **$1.9\text{V}$ of usable range**, compared to ~0.5V in Ver1, cloudSmoker1.

---

## Voltage vs Temperature (cloudSmoker2)

| Temp (°C) | Voltage (V) |
|-----------|------------|
| 25 | 2.9 |
| 40 | 2.6 |
| 54 | 2.2 |
| 70 | 1.6 |
| 85 | 1.2 |
| 95 | 1.0 |

### Approximate Response Curve

    Voltage (V)
    3.3 ┤
    3.0 ┤ *
    2.7 ┤  *
    2.4 ┤    *
    2.1 ┤      *
    1.8 ┤         *
    1.5 ┤            *
    1.2 ┤               *
    0.9 ┤                  *
        └──────────────────────────────
         25   40   54   70   85   95   Temp (°C)

### Interpretation



---

## Results: cloudSmoker2 vs cloudSmoker1 Comparison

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
| Voltage vs Temperature Comparison between cloudSmoker Versions with Different Bias Resistor Selection |

## ADC Pinout

Pinout for U6 (ADS1115IRUGR):

| Pin number | Pin name  | Pin net      |
|:------------:|-----------|--------------|
| 10| SCL| I2C\_SCL\_5V|
| 9          | SDA       | I2C\_SDA\_5V |
| 8          | VDD       | +5V          |
| 7          | AIN3      | MEAT3        |
| 6          | AIN2      | MEAT2        |
| 5          | AIN1      | MEAT1        |
| 4          | AIN0      | PIT          |
| 3          | GND       | GND          |
| 2          | ALERT/RDY | NC           |
| 1          | ADDR      | GND          |
