# Thermistor Front-End Design — Bias Resistor Selection

## Background: Ver1 to Ver2 Evolution

For **cloudSmoker1**, the thermistor front-end design was [tuned directly](https://github.com/cwgstreet/cloudSmoker/wiki/V1-Design-Consideration_Thermistors-Module_optimisation) for how a barbecue smoker is actually operated. At the time, the overarching goal was simple: get a clean, confident reading exactly when the cook was hit or maintaining a specific band. For the meat probe, that meant tracking around **95°C (203°F)** for a brisket. For the pit probe, it meant stabilizing a low-and-slow profile around **110–130°C (225–250°F)**. This is illustrated in the plot below.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/Maverick%20probes%20volt%20div%20sensitivity%20optimised.png?raw=true" width="70%">

Although this approach optimised measurement accuracy at the target "brisket done" temperature, it also led to accuracy trade-offs at lower temperatures, both as the brisket went through its cook or if alternative meat cuts with lower meat done temps were cooked.   What wasn’t fully appreciated during the cloudSmoker1 design was how dramatically the choice of the voltage divider's bias resistor shapes the **entire behavior of the curve** and too much emphasis was placed on the final target temperature. The cloudSmoker2 design revisited this with the benefit of hindsight, a better grasp of the real-world trade-offs, and a broader design intent: **Support a wider variety of low-temp and high-temp cooking styles while making much better use of the ADC's full dynamic range.**

---

## The Thermistor Profile

The Maverick ET-732 / ET-733 probes utilize a high-quality **Semitec 105GT-2 thermistor**. Unlike common 10kΩ retail temperature probes, this component has unique characteristics that complicate broad-range scaling:
* **R₂₅ = 1,000 kΩ (1 MΩ)** — an exceptionally high baseline resistance at room temperature.
* **β ≈ 4608 K** — a high beta value, which creates an aggressively steep exponential resistance drop as things heat up.

Looking at the [datasheet curve](https://github.com/cwgstreet/cloudSmoker/blob/6454d1040dfc533738b9f20584e6b3c86363ff8c/Hardware/Thermistor%20datasheet/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf)* , the sheer scale of the resistance swing becomes obvious:

| Target Temperature | Approximate Thermistor Resistance ($R_{ntc}$) |
| :--- | :--- |
| **25°C** (Ambient Room) | 1,000 kΩ |
| **54°C** (Rare Beef Roast) | ~240 kΩ |
| **70°C** (Brisket Stall Phase) | ~120 kΩ |
| **95°C** (The Brisket "Done" Target) | ~50 kΩ |
| **130°C** (Upper Pit Cooking Limit) | ~20–30 kΩ |

Because the resistance drops by orders of magnitude across the cooking window, the selection of the fixed bias resistor dictates exactly where on the $S$-curve the analog resolution gets concentrated.

---

## Lessons from cloudSmoker1 

### cloudSmoker11 Implementations:
* **Meat Probe Channel:** 75 kΩ (1%) fixed bias resistor.
* **Pit Probe Channel:** 9.09 kΩ (1%) fixed bias resistor.

### The Rationale and the Trade-offs
Reviewing cloudSmoker1 performance provided several performance insights. 

For the **Meat Probe (9.09 kΩ)**, the value was chosen to sit in the same ballpark as the thermistor's resistance during the mid-to-late stages of a cook. This approach works well enough; it provided clean sensitivity around **60–90°C**, kept the impedance manageable, and generated a usable voltage swing at the top end. However, it compressed resolution significantly at lower temperature zones.

The **Pit Probe (75 kΩ)** design was more deliberate, though highly unconventional. Instead of centering sensitivity right in the middle of the **110–130°C** pit operating band, the low bias resistor value **intentionally pushed the peak sensitivity point past the target operating range (~130°C+)**. 

This choice meant accepting lower raw voltage sensitivity inside the active pit range, but it bought us an incredibly smooth, flattened, and highly linear response curve through the core cooking band. It was a classic engineering compromise: swapping maximum possible $dV/dT$ sensitivity for smoother control loop predictability. 

### Why Ver1 Needed Modernizing
As the project evolved to handle a wider scope of cooking profiles (such as tracking low-temperature beef roasts finishing down around **50–60°C**), the drawbacks of the split cloudSmoker1 bias resistor configuration became obvious:
1. Low-temperature cooks suffered from a severe lack of analog resolution.
2. The ADC's dynamic window was poorly utilized, leading to flat voltage clipping across long stretches of the scale.
3. Firmware became more complex as it had to handle completely different scaling calculations for different physical probe jacks.

---

## cloudSmoker Ver2 Strategy

Maximum analog sensitivity across a voltage divider occurs when the value of the fixed bias resistor is equal to the resistance of the thermistor at the specific temperature you care about most ($R_{bias} \approx R_{ntc}$). 

Instead of choosing a narrow target or forcing a compromised control profile like in Ver1, Ver2 aims to sweep a balanced, high-resolution footprint across the full breadth of the cooking envelope. Reviewing our target zones:
* **~300 kΩ** required to center at **50°C**
* **~120 kΩ** required to center at **70°C**
* **~50 kΩ** required to center at **95°C**

By landing right on **120 kΩ**, we center the peak sensitivity engine perfectly at the core of the brisket stall phase, while leaving more than enough headroom on either side to clean up low-temperature and high-temperature measurements.

### The Unified Choice
* **Selected Bias Resistor:** 120 kΩ (High-precision 0.1% tolerance to eliminate per-channel variance)

---

## Ver2 Behavioral Mapping (5V Rails)

By moving to a unified 120 kΩ hardware layout running on a **5.0V system rails**, the voltage division behaves beautifully across the ADC inputs:

$$\text{V}_{out} = 5.0\text{V} \times \left( \frac{R_{ntc}}{R_{bias} + R_{ntc}} \right)$$

| Temperature | $R_{ntc}$ Value | $V_{out}$ (Assuming 5.0V ADC Rail) |
| :---: | :---: | :---: |
| **25°C** | 1,000 kΩ | ~4.46 V |
| **54°C** | 240 kΩ | ~3.33 V |
| **70°C** | 120 kΩ | ~2.50 V |
| **95°C** | 50 kΩ | ~1.47 V |
| **130°C** | 25 kΩ | ~0.86 V |

### Performance Breakthroughs
* **Dynamic Range Maximization:** We now utilize a vast **~2.5V swing** across the active cooking range, compared to the cramped fractions of a volt seen in V1's worst-case profiles.
* **Hardware Harmonization:** All analog channels on the PCB are completely identical. Any probe jack can handle a pit or meat probe interchangeably, with scaling handled cleanly and uniformly by the core firmware.

---

## Summary Comparison

| Metric / Scenario | Ver1 Meat (75k) | Ver1 Pit (9.09k) | Ver2 Unified (120k) |
| :--- | :---: | :---: | :---: |
| **Low-Temp Resolution (50–60°C)** | Moderate | Poor | **Excellent** |
| **Mid-Range Stall (60–80°C)** | Good | Moderate | **Excellent** |
| **Finished Target (~95°C)** | Excellent | Good | **Good** |
| **Pit Operating Range (110–130°C)**| Moderate | Smooth / Flat | **Good** |
| **Total ADC Rail Utilization** | Moderate | Poor | **High** |
| **Hardware Consistency** | Fragmented | Fragmented | **Uniform** |

---

## Final Design Position

Ver2 adopts **a single, high-precision 120 kΩ resistor across all thermistor channels**. 

Revisiting the layout wasn't about trying to improve raw system math accuracy—with a modern external ADC and solid firmware filtering, any of these setups can compute a number. Instead, selecting 120 kΩ is about choosing exactly where to drop our real-world resolution. This layout simplifies the PCB routing, unifies the firmware scaling engine, and opens up the full dynamic scale of the ADC exactly where the physics of the cook demand it most.

---
<div align="right">
  <img src="https://github.com/cwgstreet/cloudSmoker/blob/2bfab04b95388c7ae71c3d2b0df8cb1d8890a34b/Images/CloudSmoker2%20graphic.png?raw=true" width="200" alt="CloudSmoker2 Graphic">
</div>

### cloudSmoker BBQ Temperature Monitor &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Licenses: GPLv3 / CC BY-NC-SA 4.0
___