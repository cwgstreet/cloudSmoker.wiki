# RC Filter: Optimised 16Hz Low-Pass Filter

<img align="right" height="150" src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/e302c4cffa8bb0895230cad69e6e75134fb9bc5d/Images/RC-filter.jpg">

The combination of the high thermistor impedance (R25 = 1M ohm) and long 6ft cables on the temperature probes acts like an antenna and makes EMI signal degradation into an issue that must be mitigated.  The cloudSmoker1 unit successfully implemented a 16 Hz low pass filter adjacent to the ADC to minimise external noise (ie most likely mains hum at ~50 Hz). 

The RC filter design employed in cloudSmoker1 consisted of a 100 k ohm resistor placed in series with a 0.1 uF polyester film capacitor.

During the cloudSmoker2 technical review, it became apparent that the ver1 component value choices could be improved.   Furthermore, the higher sensitivity / precision 16 bit ADC (ADS1115) used in cloudSmoker2, is anticipated to further exacerbate any noise issues over the Ver1 10-bit ADS1015 ADC.



## Filter Specifications
* **Target Cutoff Frequency:** ~15.9 Hz
* **Updated Component Values:** 10k Ohm Resistors (R8, R9, R11, R12) + 1.0 uF Capacitors (C5-C8)
* **Calculation:** 1 / (2 * pi * 10,000 * 0.000001) = 15.91 Hz

## Technical Justification for revising component values to 10k Ohm / 1.0 uF:
1. Input Loading Protection: The ADS1115 has finite input impedance. High series resistance (100k Ohm in cloudSmoker1) in the filter creates a voltage divider with the ADC's internal resistance, leading to significant temperature measurement offsets. Reducing the filter resistor to 10k Ohm minimizes this error.
2. Thermal Noise Reduction: Higher resistance generates more Johnson-Nyquist (thermal) noise. Lowering the resistor to 10k Ohm keeps the noise floor lower in the sensitive quieter analog region of the pcb.
3. Sampling Stability: The ADS1115 multiplexer switches between meat probes. A 1.0 uF capacitor provides a much more stable voltage source for the ADC's internal sampling capacitor than a 0.1 uF capacitor, preventing "sag" during the measurement cycle.

## Layout Note
The RF Filter, particularly the **1.0 uF capacitor** should be placed as physically close to the ADS1115 input pins (AIN0, AIN1, AIN2, AIN3) as possible to ensure maximum filtering efficiency.

---

> [!NOTE]
> **Component Substitution: Low-Pass Filter Modification**
>
> Due to a JLCPCB parts shortfall during the cloudSmoker2 (Ver2f) board assembly run, the analog signal conditioning low-pass filter resistors were changed from **10kΩ** to **9.1kΩ** (0603). 
> * **Original Cutoff Frequency ($f_c$):** 15.9 Hz
> * **New Cutoff Frequency ($f_c$):** 17.5 Hz
> * **Impact:** Minor 1.6 Hz shift. High-frequency noise rejection remains excellent for the ADS1115 ADC, and no firmware averaging changes are required.