# Thermistor Front-End Design — Bias Resistor Selection

## Background: Ver1 to Ver2 Evolution

In **cloudSmoker Ver1**, the thermistor front-end design was not arbitrary — it was intentionally tuned for how a barbecue smoker is actually used.

At the time, the primary goal was simple: `Detect when the cook is “done” with good stability and confidence.`

For a brisket, that meant around **95°C (203°F)**, and for the pit, maintaining a stable **low-and-slow temperature band (~110–130°C / 225-250°F)**.

What wasn’t fully appreciated at the time was how strongly the **bias resistor choice shapes the entire measurement behaviour**.  

Ver2 revisits this with a better understanding of the trade-offs, and with a broader goal: <br>
**`Support a wide range of cooks while making better use of the ADC dynamic range.`**

---

## The Thermistor

The Maverick ET-732 / ET-733 probes use a **Semitec 105GT-2 thermistor** with:

- **R₍25₎ = 1 MΩ**
- **β ≈ 4608 K**

This is a relatively high-impedance, high-beta thermistor compared to many common NTC probes.

### Typical Resistance Curve

| Temperature | Resistance |
|------------|-----------|
| 25°C | 1,000 kΩ |
| 54°C | ~240 kΩ |
| 70°C | ~120 kΩ |
| 95°C | ~50 kΩ |
| 130°C | ~20–30 kΩ |

This very wide resistance range is what makes bias resistor selection so critical.

---

## cloudSmoker Ver1

### Actual Implementation

- **Meat Probe:** 75 kΩ (1%)  
- **Pit Probe:** 9.09 kΩ (1%)  

---

## Ver1 Design Intent 

With hindsight and following deeper analysis, the Ver1 design can be understood much more clearly.

### Meat Probe (75 kΩ)

The meat probe bias resistor was chosen to sit in the same order of magnitude as the thermistor resistance in the **mid-to-upper cooking range**.

This had the effect of:

- Providing reasonable sensitivity around **60–90°C**
- Producing a fairly usable voltage swing across the cooking range
- Maintaining manageable impedance for the ADC

It wasn’t perfectly centred, but it was directionally aligned with the thermistor curve.

---

### Pit Probe (9.09 kΩ)

The pit probe design was more deliberate — and more interesting.  Rather than maximising sensitivity at the pit temperature, the design: `**Intentionally pushed the peak sensitivity above the operating range**`

This had several effects:

- The **dV/dT peak was shifted toward ~130°C+**
- The actual pit range (~110–130°C) sat on a **smooth, gently sloping region**
- The response became **more linear and predictable**, rather than highly curved

In practical terms:

- Less sensitivity than theoretically possible  
- But more stable and easier to control  

This is a subtle but valid engineering trade-off.

---

## Ver1 Behaviour Summary

### Meat Probe (75 kΩ)

- Reasonable mid-range sensitivity  
- Moderate use of ADC range  
- Slight bias toward higher temperatures  

### Pit Probe (9.09 kΩ)

- Reduced sensitivity in pit range  
- Very smooth response curve  
- Peak sensitivity pushed beyond operating range  

---

## Limitations Observed in Ver1

As usage broadened beyond brisket-style cooks, several limitations became apparent:

- Lower temperature cooks, such as beef roasts (~50–60°C) lacked resolution  
- ADC range was not fully utilised  
- Behaviour differed significantly between probe types  
- Design was not easily generalised  

---

## cloudSmoker Ver2

### Design Goals

For Ver2, the goals shift toward a more general-purpose measurement system:

1. Support a wide cooking range (~50°C to 95°C for meat)  
2. Maintain good behaviour in the pit range (~100–130°C)  
3. Improve use of ADC dynamic range  
4. Simplify hardware and firmware design  

---

## Bias Resistor Strategy (Ver2)

A useful rule of thumb: `**Maximum sensitivity occurs when the bias resistor is approximately equal to the thermistor resistance at the temperature of interest.**`

Rather than optimising for a single temperature, Ver2 aims to **balance performance across the full cooking range**.

From the thermistor curve:

- ~300 kΩ at 50°C  
- ~120 kΩ at 70°C  
- ~50 kΩ at 95°C  

This places the “centre of interest” roughly around: `**~120 kΩ**`

---

## Ver2 Implementation

### Unified Bias Resistor

- **Selected:** 120 kΩ (0.1%)  
- **Acceptable range:** 100 kΩ – 150 kΩ  

---

## Ver2 Behaviour

With a 120 kΩ bias resistor (3.3V system):

| Temp | Voltage |
|------|--------|
| 25°C | ~2.9 V |
| 54°C | ~2.2 V |
| 70°C | ~1.6 V |
| 95°C | ~1.0 V |

### Key Characteristics

- ~1.9 V usable range (vs ~0.5 V in worst Ver1 cases)  
- Good sensitivity across entire cooking range  
- Balanced behaviour between meat and pit use  

---

## Ver2 vs Ver1 Comparison

| Feature | Ver1 Meat (75k) | Ver1 Pit (9k) | Ver2 (120k) |
|--------|----------------|--------------|------------|
| Low-temp performance | ⚠️ moderate | ❌ poor | ✅ good |
| Mid-range (60–80°C) | ✅ good | ⚠️ moderate | ✅ strong |
| High-temp (~95°C) | ✅ good | ✅ strong | ✅ good |
| Pit range (110–130°C) | ⚠️ moderate | ✅ smooth/stable | ✅ good |
| ADC utilisation | ⚠️ moderate | ❌ poor | ✅ high |
| Consistency | ❌ mixed | ❌ mixed | ✅ uniform |

---

## Key Insight

The most important takeaway from revisiting this design is: `**Bias resistor choice shapes where resolution is concentrated — not overall system accuracy.**`

With a modern ADC and proper filtering:

- All designs provide more than enough raw resolution  
- Real-world accuracy is dominated by:
  - thermistor tolerance  
  - probe variation  
  - thermal effects  

---

## Final Design Position

Ver2 adopts:

> **A single ~120 kΩ bias resistor across all thermistor channels**

because it:

- Simplifies hardware  
- Provides consistent behaviour  
- Makes better use of ADC range  
- Performs well across all cooking scenarios  

while still maintaining adequate performance in the pit control range.

---

## Closing Reflection

Looking back, the Ver1 design — particularly the pit probe approach — was not wrong. It was an example of:

> **Designing for control behaviour rather than maximum sensitivity**

Ver2 simply reframes the problem:

> From a single-use optimisation → to a balanced, general-purpose measurement system