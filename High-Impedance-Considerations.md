# High-Impedance Thermistors (1 MΩ) - Design Considerations 

While the **1 MΩ** thermistor, such as the Semitec 105GT-2 used in Maverick probes, solves high-temperature resolution issues, it introduces specific design challenges. In circuit design, high impedance is a double-edged sword: it saves power but makes the signal incredibly fragile.

---

### 1. Sensitivity to Electromagnetic Interference (EMI)
This is the biggest hurdle. A high-impedance circuit acts like an antenna.

* **The Physics:** Because the resistance is so high, very little current is flowing. It takes only a tiny amount of induced current from nearby electronics (like a phone, a microwave, or a wireless transmitter) to create a significant "ghost" voltage.
* **The Result:** Temperature readings can jump or flicker wildly if the probe wire is near other devices. Designers must add significant **low-pass filtering** (capacitors) to the input to "smooth out" this noise.

### 2. Leakage Current and Humidity Issues
In a standard $10\text{ k}\Omega$ system, a tiny bit of moisture in the probe jack is negligible. In a $1\text{ M}\Omega$ system, **surface leakage** becomes a major error source.

* **The Problem:** Humidity or contaminants (like "meat juice") in the plug create a parallel resistance path.
* **The Math:** If your thermistor is at $1\text{ M}\Omega$ and a film of moisture creates a $5\text{ M}\Omega$ "leak" across the connector, your total resistance ($R_{total}$) drops:
    $$R_{total} = \frac{R_1 \times R_2}{R_1 + R_2} = \frac{1\text{M} \times 5\text{M}}{1\text{M} + 5\text{M}} \approx 833\text{ k}\Omega$$
* **The Error:** The thermometer interprets the lower resistance as a much higher temperature. This is why high-impedance probes are notoriously sensitive to steam or water ingress.

### 3. ADC Input Impedance Loading
Most microcontrollers use a **Voltage Divider** connected to an Analog-to-Digital Converter (ADC).

* **The Conflict:** ADCs have an internal "sampling capacitor" that must charge to take a reading. If the source impedance is $1\text{ M}\Omega$, the capacitor cannot charge fast enough before the ADC triggers.
* **The Fix:** Designers must either:
    1.  **Slow down the sampling rate** to allow for longer charging times.
    2.  **Add an Op-Amp Buffer** (Voltage Follower) between the thermistor and the ADC to "drive" the signal.  Rather than add components and make the design more complex, cloudSmoker2 employs the first solution as fast sampling speed is not required.

### 4. Limited Low-Temperature Range
While the $1\text{ M}\Omega$ thermistor is optimized for $225^\circ\text{F}$ ($107^\circ\text{C}$), it performs poorly near freezing ($32^\circ\text{F} / 0^\circ\text{C}$).

* At these lower temperatures, the resistance of a 105GT-2 climbs toward **$3\text{ M}\Omega$ to $5\text{ M}\Omega$**.
* The signal becomes so weak that the system may struggle to distinguish between a "very cold" environment and a "probe unplugged" state (open circuit).

### 5. Parasitic Capacitance (Slow Response Time)
Every wire has a small amount of "parasitic capacitance." Combined with $1\text{ M}\Omega$ resistance, this creates a significant **RC (Resistor-Capacitor) time constant**.

* This slows the rate at which the electrical signal "settles" after a temperature change. While meat temperature changes slowly, a high RC constant can cause the digital readout to lag several seconds behind the physical reality of the probe.

---

### Summary of Trade-offs

| Challenge | Impact on User | Engineering Solution |
| :--- | :--- | :--- |
| **EMI / Noise** | Erratic temperature jumps | Shielded cables & filtering capacitors |
| **Moisture Leakage** | Massive "false high" readings | High-quality, sealed silicone junctions |
| **ADC Loading** | Inaccurate readings | Op-Amp buffers or slower ADC clock |
| **Resolution** | Great at $250^\circ\text{F}$, poor at $0^\circ\text{F}$ | Optimized lookup tables in firmware |