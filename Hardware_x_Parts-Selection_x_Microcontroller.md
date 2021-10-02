The following subsections discusses the design logic behind the hardware selections:

### 2.2 Microcontroller

Looking over my design objectives, I immediately gravitated to an Arduino development board solution given the huge amount of support and examples around for this popular open source microcontroller platform.  Several of the more sophisticated projects found online centre around a Raspberry Pi,  but using a tiny computer versus a microcontroller seemed way overkill for my needs and would only drive up costs. 

However, most low cost Arduino boards do not have built-in wireless connectivity which caused me to evaluate various external wireless solutions such as WiFi, Bluetooth LE, Zigbee, etc.  Ultimately, wifi seemed to be the simplest solution for my application which led me to Espressif’s 3.3V ESP8266 chip which has rapidly became the darling of the hobbyist IoT community.

Initially, I planned to use this in conjuntion with an Arduino microcontroller (probably a 3.3V Adruino Pro mini to make it voltage compatible; I even went so far as to purchase several), however, upon further investigation, I realised that the ESP8266 **is a microcontroller** in its own right, actually with superior specs to the AT microcontrollers driving most Arduinos.  Even better, the open source community has extended the Arduino IDE to encompass the ESP8266, making it relatively easier / familiar to program.

#### 2.2.1 ESP8266 Selection ####
There are a number of low cost ESP8266 based boards out there, each with their own pros and cons.  At the end of the day, I decided to choose two:  A NodeMCU Ver1 Development board and an AI-Thinker ESP-07 variant.  The NodeMCU board was relatively more costly but already configured to be breadboard and programming friendly plus it has built in 3.3V voltage regulation and an onboard serial to USB chip.  I decided to use this board for initial prototyping and then port the system to the lower cost ESP-07 module. 

The ESP-07 module has a reasonably large number of pins exposed (pinout is same as ESP-12 variant) but has the advantage of having both an module mounted ceramic antenna as well as a connection for an external antenna connection point.  Given I intended to use this project beside my barbecue in an outside area where my home Wifi signal can be intermittent, I was attracted to this feature.  Note that the ESP-07 contains a zero-ohm smd resistor to the on-module ceramic antenna that must be removed if the external antenna is to be use. Leaving both antennas functioning will result in poor impedance matching. 

One downside of the ESP-07 module is that it only has 1 MB Flash while the similar ESP-12 module has 4 MB.  Wifi is 2.5 Ghz only.

Other downsides of the ESP-07 module (but not unique to this module) is that 

1. pinspacing is not breadboard friendly, 
2. requires 3.3V and a relatively high current source, with no onboard power regulation and 
3. requires a serial interface like a FTDI board for flash programming.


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


#### 2.2.3 Adaptor Plate ####
To make it easier to work with the ESP-07, I purchased one of the commonly available adaptor plates.  This plate allows you to solder on the ESP8266 ESP07 (or ESP12 which has the same pinout) and then add breadboard friendly spacing header pins.  The adaptor plate also has a pad for a voltage regulator and has an onboard LED (which I may remove to reduce power draw and increase battery life).  Although the plate is quite large, spanning most of a typical M2 breadboard, many people use it to span across the power rails of two side-by-side M2 breadboards.

I only used the adaptor plate for breadboard tests as the ESP-07 is mounted directly onto my pcb.

<img src="https://www.fabtolab.com/image/cache/data/Radio/Wifi/espplt2-900x700.jpg" width="500">


-20x4-hd44780-lcd-with-ywrobot-lcm1602-iic-v1-piggyback-i2c-gpio-expander-to-my-raspberry-pi

