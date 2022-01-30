# Appendix - Depreciated Design Work


*Note:  The decision to move to an external I2C ADS1015 ADC module meant I no longer had to level shift voltages to meet the ESP8266's 0-1V ADC requirement*

## A4 - Thermistors Module 
 
The Thermistor module consists of the thermistor temperature measurement, signal scaling and conditioning plus multiplexing to manage having two thermistor sensors for a single ADC pin on the ESP8266 microcontroller. 
 
Dave at *Internet at Home Things* has an informative blog "[8 ESP8266 analog inputs for 22 cents](https://internetofhomethings.com/homethings/?p=530)" which got me thinking about a couple of ideas: 
1. multiplexing to get around using multiple sensors with only a single ESP8266 ADC and 
1. using a non-inverting amplifier (OpAmp) to better scale the output thermistor voltages to the ESP8266 ADC voltage requirements (~0-1V)

This section covers a) accuracy requirements and management, b) optimisation of the thermistor sensitivity, c) OpAmp voltage level shifting and d) signal multiplexing.

