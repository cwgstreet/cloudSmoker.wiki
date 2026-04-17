# Thermistor Front-End Design

## Background: Ver1 to Ver2 Evolution

In **cloudSmoker Ver1**, the meat probe thermistor front-end was [deliberately optimised](V1-Design-Consideration_Thermistors-Module_optimisation) for a very specific use case: accurately detecting when a brisket reaches its “done” temperature (~95°C / 203°F).

At the time, that made sense. The goal wasn’t to build a general-purpose thermometer—it was to nail one very important temperature reliably.

The probes used (Maverick ET-732 / ET-733) contain a **Semitec 105GT-2 thermistor** with a nominal resistance of **1 MΩ at 25°C** and a relatively high **β ≈ 4608 K**. That higher beta value means the resistance drops off more steeply with temperature than many common thermistors, which has a noticeable impact on how the divider behaves.

### Typical Probe Resistance

| Temperature | Resistance |
| :--- | :--- |
| $25^\circ\text{C}$ | $1,000\text{ k}\Omega$ |
| $54^\circ\text{C}$ | $\approx 240\text{ k}\Omega$ |
| $70^\circ\text{C}$ | $\approx 120\text{ k}\Omega$ |
| $95^\circ\text{C}$ | $\approx 50\text{ k}\Omega$ |

That’s a very wide range, and it immediately tells us that the choice of **bias resistor** ($R_{bias}$) is going to dominate how the system behaves.

---

## Ver1 Design Approach

For the meat probe in Ver1, a **$9.09\text{ k}\Omega$ (1%)** bias resistor was selected.

Looking back, this was a very intentional decision—it just came with trade-offs that only really show up when you try to generalise the design.

### The Intent

The goal was to maximise sensitivity right where it mattered most:

- Maximise $dV/dT$ near $\approx 95^\circ\text{C}$  
- Stretch the voltage response in the “brisket done” region  
- Accept compression elsewhere as a trade-off  

The pit probe, by contrast, used a **$75\text{ k}\Omega$** resistor, which produced a much more balanced response simply because it was closer to the thermistor resistance in its operating range.

---

## Ver1 Behaviour

With such a low bias resistor relative to the thermistor, the divider output sits very close to the supply rail for most of the cook.

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 3.27\text{V}$ |
| $54^\circ\text{C}$ | $\approx 3.20\text{V}$ |
| $95^\circ\text{C}$ | $\approx 2.80\text{V}$ |

In practice, that means the entire cooking range is compressed into roughly **$0.5\text{V}$** of ADC range.

You do get excellent sensitivity near 95°C—but below about 60°C, the signal barely moves.

---

## Strengths & Limitations

### Strengths of Ver1

Ver1 does exactly what it was designed to do:

- Very stable and sensitive at brisket finishing temperatures  
- Simple and robust analog design  
- Low output impedance, which is easy for the ADC to sample  

### Limitations Identified

The limitations only become obvious when you try to use the system more broadly:

- Resolution at lower temperatures ($50\text{--}60^\circ\text{C}$) is poor  
- The ADC range is heavily underutilised  
- Operating close to the supply rail increases sensitivity to noise and reference variation  
- The behaviour is strongly skewed toward a narrow temperature band  

---

## Ver2 Design Goals

For Ver2, the goal shifts from a single-use optimisation to a more general-purpose measurement system.

In practical terms:

1. Support a wider cooking range (~50°C to 95°C)  
2. Improve resolution at lower temperatures  
3. Make better use of the ADC dynamic range  
4. Keep the analog front-end simple and predictable  

---

## Revised Bias Resistor Strategy

A useful rule of thumb for thermistor dividers is:

> **Maximum sensitivity occurs when the bias resistor is approximately equal to the thermistor resistance at the temperature of interest.**

Instead of optimising for a single temperature, Ver2 aims to balance performance across the full cooking range.

With the correct β = 4608 curve, the thermistor resistance over the cooking range looks like this:

- ~300 kΩ at 50°C  
- ~120 kΩ at 70°C  
- ~50 kΩ at 95°C  

That places the midpoint of interest (around $65\text{--}70^\circ\text{C}$) at roughly:

> **$R_{thermistor} \approx 120\text{ k}\Omega$**

---

## Ver2 Bias Resistor Selection

Based on that, the revised recommendation is:

- **Selected:** $120\text{ k}\Omega$ (0.1%)  
- **Acceptable Range:** $100\text{ k}\Omega$ to $150\text{ k}\Omega$  

This is slightly lower than the earlier 150 kΩ estimate, reflecting the steeper curve of the actual thermistor.

---

## Resulting Behaviour (Ver2)

With a **$120\text{ k}\Omega$** bias resistor (3.3V system), the voltage distribution becomes much more balanced:

| Temp | Voltage |
| :--- | :--- |
| $25^\circ\text{C}$ | $\approx 2.9\text{V}$ |
| $54^\circ\text{C}$ | $\approx 2.2\text{V}$ |
| $70^\circ\text{C}$ | $\approx 1.6\text{V}$ |
| $95^\circ\text{C}$ | $\approx 1.0\text{V}$ |

This gives close to **$1.9\text{V}$ of usable range**, compared to ~0.5V in Ver1.

---

## Voltage vs Temperature (Ver2)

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

The improvement over Ver1 is immediately obvious:

- The signal now spans a much larger portion of the ADC range  
- The slope is reasonably consistent across the cooking range  
- Lower temperatures are no longer compressed near the rail  
- High-temperature performance remains strong, just less artificially amplified  

---

## Results: Ver2 vs Ver1 Comparison

Feature | Ver1 (9k) | Ver2 (~120k)
-- | -- | --
25°C resolution | ❌ very poor | ✅ good
54°C resolution | ⚠️ mediocre | ✅ strong
95°C resolution | ✅ excellent | ✅ good
ADC utilisation | ❌ poor | ✅ high
robustness | ⚠️ moderate | ✅ better

---

## Closing Thoughts

The Ver1 design wasn’t wrong—it was just highly specialised.

By revisiting the thermistor model with the correct β value and stepping back from single-point optimisation, Ver2 lands in a much more balanced place.

The key shift is simple:

> Instead of maximising sensitivity at one temperature, the goal is now to **maintain good sensitivity across the entire cooking range**.

In practice, that makes the system far more useful without adding any real complexity.