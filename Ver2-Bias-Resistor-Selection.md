# Thermistor Front-End Design — Bias Resistor Selection

## Background: Design Evolution

For **cloudSmoker1**, the thermistor front-end design was [tuned directly](https://github.com/cwgstreet/cloudSmoker/wiki/V1-Design-Consideration_Thermistors-Module_optimisation) for how a barbecue smoker is actually operated. At the time, the overarching goal was simple: get a clean, confident reading exactly when the cook was hit or maintaining a specific band. For the meat probe, that meant tracking around **95°C (203°F)** for a brisket. For the pit probe, it meant stabilizing a low-and-slow profile around **110–130°C (225–250°F)**. This is illustrated in the plot below.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/Maverick%20probes%20volt%20div%20sensitivity%20optimised.png?raw=true" width="70%">

Although this approach optimised measurement accuracy at the target "brisket done" temperature, it also led to accuracy trade-offs at lower temperatures, both as the brisket went through its cook or if alternative meat cuts (with lower meat done temps) were cooked.   What wasn’t fully appreciated during the cloudSmoker1 design was how dramatically the choice of the voltage divider's bias resistor shapes the **entire behavior of the curve** and too much emphasis was placed on greatest accuracy at the final target temperature. The cloudSmoker2 design revisits this with the benefit of hindsight, a better grasp of the real-world trade-offs, and a broader design intent: **Support a wider variety of low-temp and high-temp cooking styles while making much better use of the ADC's full dynamic range.**

---

## The Thermistor Profile

The Maverick ET-732 / ET-733 probes utilize a high-quality **Semitec 105GT-2 thermistor**. Unlike more common 10kΩ retail temperature probes, this component has unique characteristics that complicate broad-range scaling:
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

### cloudSmoker1 Implementation:
* **Meat Probe Channel:** 75 kΩ (1%) fixed bias resistor.
* **Pit Probe Channel:** 9.09 kΩ (1%) fixed bias resistor.

### Rationale and Trade-offs
Reviewing cloudSmoker1 performance provided several performance insights. 

For the **Meat Probe (9.09 kΩ)**, the value was chosen to sit in the same ballpark as the thermistor's resistance during the mid-to-late stages of a cook. This approach works well enough; it provids clean sensitivity around **60–90°C**, keeps the impedance manageable, and generates a usable voltage swing at the top end. The trade-off is that it significantly compresses resolution at lower temperature ranges.

The **Pit Probe (75 kΩ)** design was focused on the typical pit temperature target of ~140 degC.  For long and slow smoking cooks, the goal is to get the pit temperature quickly up to target and maintain it there over a long duration; accuracy on the way up is less important.  

This choice meant accepting lower raw voltage sensitivity inside the active pit range, but it bough a smooth, flattened, and highly linear response curve through the target temperature band; eg an engineering compromise to swap maximum possible $dV/dT$ sensitivity for smoother control loop predictability. 

### cloudSmoker1 limitations
As the project evolved to handle a wider scope of cooking profiles (such as tracking low-temperature beef roasts that finished down around **50–60°C**, much lower than brisket done temps of ~90°C), the drawbacks of the split cloudSmoker1 bias resistor configuration became evident:
1. Low-temperature cooks suffered from a noticeable lack of analog resolution.
2. The ADC's full dynamic window was poorly utilized, leading to flat voltage clipping across long stretches of the scale.
3. Firmware was more complex as it had to handle completely different bias resistor scaling calculations for different physical probe jacks.

---

## cloudSmoker2 Design Strategy

Maximum analog sensitivity across a voltage divider occurs when the value of the fixed bias resistor is equal to the resistance of the thermistor at the specific temperature you care about most ($R_{bias} \approx R_{ntc}$). 

Instead of choosing a narrow target or forcing a compromised control profile like in cloudSmoker1, cloudSmoker2 aims to employ a more balanced, high-resolution approach across the full breadth of the cooking envelope. 

### Met Probe(s) Bias Resistor Selection

Reviewing the target zones:
* **~300 kΩ** required to center at **50°C**
* **~120 kΩ** required to center at **70°C**
* **~50 kΩ** required to center at **95°C**

By landing right on **120 kΩ**, the peak sensitivity is centred perfectly at the core of the brisket stall phase, while leaving more than enough headroom on either side to clean up low-temperature and high-temperature measurements.

### Pit Probe Bias Resistor Selection
Based on this design review, it was decided not to continue the ver1 approach of having individually tuned pit and meat probe bias resistors and to standardise on a single bias resistor value of 120 kΩ for pit and meat probe alike:

* BOM, board and firmware simplication with single bias resistor across four probes
* interchangeable pit and meat probe jacks 
* insignificant loss of accuracy on pit temperature measurement. 

### Selected Bias Resistor (Pit and Meat Probes):
**120 kΩ (High-precision 0.1% tolerance to eliminate per-channel variance)**

---

## ADC Voltage

The cloudSmoker2 design has dual 3V3 and 5V power rails but it is more optimal to power the ADC with the 5V rail for increased measurement resolution.  The trade off is that the ADS1115 I2C signals must be level shifted before reaching the 5V intolerant ESP32 microcontroller.

]
The unified 120 kΩ hardware layout running on a **5.0V system rail**, the voltage division behaves beautifully across the ADC inputs:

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
