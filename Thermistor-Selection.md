# Thermistor Selection 


The temperature measurement probes selected for cloudSmoker1 were Maverick ET-732 / ET-733 compatible probes, which were readily available and cost effective.  





## 105GT-2 High Impedance Thermistor

The Maverick ET-732/ET-733 probes use a Semitec 105GT-2 NTC thermistor with **R25 = 1 MΩ** - [datasheet here](https://github.com/cwgstreet/cloudSmoker/blob/main/Hardware/Thermistor%20datasheet/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf), which is unusually high compared with the more common 10 kΩ thermistors.  They also have a relatively high **β ≈ 4608 K**. That higher beta value means the resistance drops off more steeply with temperature than many common thermistors, which has a noticeable impact on how the bias resistor divider behaves.

The Maverick/ Semiec probe's high resistance offers several advantages for a battery-powered thermometer:

* **Very low self-heating.** At the same voltage, a 1 MΩ thermistor dissipates 1/100 of the power of a 10 kΩ thermistor.
* **Low measurement current.** A high-value divider greatly reduces the continuous current drawn from the batteries.
* **Good sensitivity.** The high-B-value 105GT-2 produces a large resistance change over the temperature range of interest, giving good temperature resolution with a relatively simple ADC.
* **Small sensing element.** The low measurement current allows the thermistor to operate with essentially negligible self-heating.

The trade-off is that the high impedance makes the circuit more sensitive to ADC input leakage, PCB contamination, cable leakage, electrical noise and the source impedance seen by the ADC. These are less significant in the original battery-powered application than they would be in a modern microcontroller design.

For cloudSmoker2, the 105GT-2 based probes are retained because of their good temperature characteristics, but the analogue front end design needs to account for their high impedance. The ADS1115 and the selected bias resistor provide a much more suitable interface than simply treating it as a conventional 10 kΩ thermistor.

The 1 MΩ thermistor choice therefore makes sense in the context of the original Maverick design: **low power consumption and negligible self-heating were more important than the low source impedance normally preferred for modern ADC inputs.**





