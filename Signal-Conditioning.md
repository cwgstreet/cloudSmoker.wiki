# RC Filter: Optimised 16Hz Low-Pass Filter

<img align="right" height="150" src="https://github.com/cwgstreet/cloudSmoker/blob/e302c4cffa8bb0895230cad69e6e75134fb9bc5d/Images/RC-filter.jpg">

Given the high thermistor impedance (R25 = 1M ohm) and long 6ft cables on the temperature probes, EMI is an issue that must be mitigated.  The cloudSmoker_v1 successfully implemented a 16 Hz low pass filter adjacent to the ADC to minimise external noise (most likely mains hum at ~50 Hz).

The RC filter employed in ver1 consisted of a 100 k ohm resistor in series with a 0.1 uF polyster film capacitor.

During the cloudSmoker_v2 technical review, it became apparent that the ver1 component value choices could be improved.  Ver2 moving to a higher sensitivity / precision 16 bit ADC (ADS1115) will further exacerbate these issues over the Ver1 10-bit ADS1015 ADC.



## Filter Specifications
* **Target Cutoff Frequency:** ~15.9 Hz
* **Updated Component Values:** 10k Ohm Resistors (R8, R9, R11, R12) + 1.0 uF Capacitors (C5-C8)
* **Calculation:** 1 / (2 * pi * 10,000 * 0.000001) = 15.91 Hz

## Technical Justification for revising component values to 10k Ohm / 1.0 uF:
1. Input Loading Protection: The ADS1115 has finite input impedance. High series resistance (100k Ohm) in the filter creates a voltage divider with the ADC's internal resistance, leading to significant temperature measurement offsets. Reducing the filter resistor to 10k Ohm minimizes this error.
2. Thermal Noise Reduction: Higher resistance generates more Johnson (thermal) noise. Lowering the resistor to 10k Ohm keeps the noise floor lower in the sensitive quieter analog region of the pcb.
3. Sampling Stability: The ADS1115 multiplexer switches between meat probes. A 1.0 uF capacitor provides a much more stable voltage source for the ADC's internal sampling capacitor than a 0.1 uF capacitor, preventing "sag" during the measurement cycle.

## Layout Note
The **1.0 uF capacitor** should be placed as physically close to the ADS1115 input pins (AIN0, AIN1, AIN2, AIN3) as possible to ensure maximum filtering efficiency.