# Appendix - Depreciated Design Work


*Note:  ESP-07 was replaced by ESP-12F or K (K has external antenna mount)*

## A1 - Microcontroller Selection

The ESP-07 module has the advantage of having both an module mounted ceramic antenna as well as a connection for an external antenna connection point.  Given I intended to use this project beside my barbecue in an outside area where my home Wifi signal can be intermittent, I was attracted to this feature.  Note that the ESP-07 contains a zero-ohm smd resistor to the on-module ceramic antenna that must be removed if the external antenna is to be use. Leaving both antennas functioning will result in poor impedance matching. 

One downside of the ESP-07 module is that it only has 1 MB Flash while the similar ESP-12 module has 4 MB.  Wifi is 2.5 Ghz only.


<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/ESP-07-with-pinout.jpg?raw=true" width="300"> 


#### 2.2.2. External Antenna ####
Given the CloudSmoker will be used outside my house, I purchased an external 2.4 GHz 3 DBI antenna to improve WiFi reception.  

* Form Color: Black + Gold
* Material: Alloy + Plastic
* Interface: PR-SMA
* Frequency Range: 2.3G - 2.5GHz
* Gain: 3 
* Size: 11cm/4.3in, extension about 9cm/3.5in

![External Antenna](https://github.com/cwgstreet/cloudSmoker/blob/main/Images/external_antenna.png?raw=true) 

Note that the ESP-07 contains a zero-ohm smd resistor to the on-module ceramic antenna that must be removed if the external antenna is to be use. Leaving both antennas functioning will result in poor impedance matching. 


#### 2.2.3 Adaptor Plate ####
To make it easier to work with the ESP-07, I purchased one of the commonly available adaptor plates.  This plate allows you to solder on the ESP8266 ESP07 (or ESP12 which has the same pinout) and then add breadboard friendly spacing header pins.  The adaptor plate also has a pad for a voltage regulator and has an onboard LED (which I may remove to reduce power draw and increase battery life).  Although the plate is quite large, spanning most of a typical M2 breadboard, many people use it to span across the power rails of two side-by-side M2 breadboards.

I only used the adaptor plate for breadboard tests as the ESP-07 is mounted directly onto my pcb.

<img src="https://www.fabtolab.com/image/cache/data/Radio/Wifi/espplt2-900x700.jpg" width="500">

#### 2.2.3 Pin-out (old design) ####

The table below lists the ESP8266 pin-out:

|**Pin** |**Function**|**Connection** | **I/O (project)** |**Comment**|
|--------|-------|---------------|-----------|----|
|VCC|Power|3.3V power rail||Analog Power 2.5V ~ 3.6V
|GND| Ground
|Rest    |Reset | Pull Low to reset chip|Input||
|CH_PD (EN)|Chip Enable|VCC / 4.7k pull-up||Pulled-high to enable ESP8266; connect to ground to disable ESP8266
|GPIO0|1) Flash mode entry (low on startup), 2) I2C	SDA| 1)GND through momentary switch <br> 2) SDA (330 ohm resistor in series to SDA to limit current <12mA) if slave becomes stuck and holds bus down |bidirectional | Pull low at startup to enter flash mode, otherwise I2C SDA pin
|ADC (Tout) |Analog-Digital Converter|MUX (4066B Quad Switch) |Input|0-1V 10-bit ADC; A0 (alias) in Arduino language
|TXD (GPI01)|Transmit|FTDI RX pin|Output|Output only
|GPIO2| 1) Pull high during startup 2) I2C SCL| VCC/4.7k pull-up|bidirectional|
|RXD (GPI03)|Receive| FTDI TX pin with 330 ohm protection resistor in series|Input|Input Only <br><br>  ESP8266 reboots following programming and 330ohm Protection resistor prevents RX shorting the programmer's output drive.
|GPI04|CLK on rotary encoder|CLK/4.7k pull-up|Input|bidirectional pin
|GPIO5|DT on rotary encoder|DT/4.7k pull-up|Input|
|GPIO6-11    ||||Unavailable; dedicated to Flash Memory
|GPIO12|CTL-B 4066B quad switch|CTL-B/3.3k pull-down|Switch-B control|Turn Switch-B on/off for multiplexing
|GPIO13|Rotary Encoder switch|SW|Input|Push switch on rotary encoder
|GPIO14|CTL-A 4066B quad switch|CTL-A/3.3k pull-down|Switch-A control|Turn Switch A on/off for multiplexing
|GPIO15|Start-up|GND/10k pull-down||Must be driven low for normal start-up;  High startup boot from SD card
|GPIO16|Deep Sleep low power enable|REST/Schottky diode (cathode towards GPIO16)|Output|GPIO16 is the only pin belonging to RTC (real time clock) module.  During deep sleep, GPIO16 pin is high.  When RTC triggers wake-up, it drives GPIO16 pin low, which also drives REST pin low, tirggering a reset.  Placing a diode between REST to GPIO16 blocks the High signal, allowing the device to wake-up




