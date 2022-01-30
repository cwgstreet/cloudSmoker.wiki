# Appendix - Depreciated Design Work


*Note:  The decision to move to an external I2C ADS1015 ADC module meant I no longer had to level shift voltages to meet the ESP8266's 0-1V ADC requirement*

## A3 - OpAmp

Despite operating at 3.3V, the ESP8266's internal ADC basically has a lower 0-1 V range requirement.  

I learnt I could use an OpAmp subcircuit to shift the thermistor voltage into the correct range and also serve as a (Voltage Follower) buffer to minimise loading effects on the thermistor temperature sensor measurements.

Many OpAmps would be suitable for my objectives, particularly newer generation rail-to-rail OpAmps, but I chose the old classic LM348 dual OpAmp as it can be driven close to ground when powered as a single source, low cost plus I already had it around in my components stashe.  

<img src="https://github.com/cwgstreet/cloudsmoker/blob/main/Images/lm358_opamp_smd.jpg?raw=true">

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/lm358_opamp_pinout.jpg?raw=true">
