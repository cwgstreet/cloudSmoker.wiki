# Appendix - Depreciated Design Work


*Note:  ESP-07 was replaced by ESP-12F or K (K has external antenna mount)*

## A1 - Microcontroller Selection

The ESP-07 module has the advantage of having both an module mounted ceramic antenna as well as a connection for an external antenna connection point.  Given I intended to use this project beside my barbecue in an outside area where my home Wifi signal can be intermittent, I was attracted to this feature.  Note that the ESP-07 contains a zero-ohm smd resistor to the on-module ceramic antenna that must be removed if the external antenna is to be use. Leaving both antennas functioning will result in poor impedance matching. 

One downside of the ESP-07 module is that it only has 1 MB Flash while the similar ESP-12 module has 4 MB.  Wifi is 2.5 Ghz only.


<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/ESP-07-with-pinout.jpg?raw=true" width="300"> 


#### 2.2.2. External Antenna ####
Given the CloudSmoker will be used outside my house, I purchased an external 2.4 GHz 3 DBI antenna to improve WiFi reception.  

* Form Color: Black + Gold
* Material: Alloy + Plastic
* Interface: PR-SMA
* Frequency Range: 2.3G - 2.5GHz
* Gain: 3 
* Size: 11cm/4.3in, extension about 9cm/3.5in

![External Antenna](https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/external_antenna.png?raw=true) 

Note that the ESP-07 contains a zero-ohm smd resistor to the on-module ceramic antenna that must be removed if the external antenna is to be use. Leaving both antennas functioning will result in poor impedance matching. 


#### 2.2.3 Adaptor Plate ####
To make it easier to work with the ESP-07, I purchased one of the commonly available adaptor plates.  This plate allows you to solder on the ESP8266 ESP07 (or ESP12 which has the same pinout) and then add breadboard friendly spacing header pins.  The adaptor plate also has a pad for a voltage regulator and has an onboard LED (which I may remove to reduce power draw and increase battery life).  Although the plate is quite large, spanning most of a typical M2 breadboard, many people use it to span across the power rails of two side-by-side M2 breadboards.

I only used the adaptor plate for breadboard tests as the ESP-07 is mounted directly onto my pcb.

<img src="https://www.fabtolab.com/image/cache/data/Radio/Wifi/espplt2-900x700.jpg" width="500">




