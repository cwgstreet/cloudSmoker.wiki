### 3.1.2 Running out of ESP8266 Pins!

One of the many ESP8266 challenges are the limited number of pins,  including a single ADC pin and only six available GPIO pins (for ESP-07/12 modules; there are even less pins on other modules).  In general, the other pins are used for start-up or IC operations. 

GPIO pins 6 to 11 are used to connect to flash memory and therefore not available for use, leaving nine remaining GPIO pins on the ESP-07/12 modules. However, three of these pins are needed for start-up / reset functions as shown in the table below:

<img src="http://www.forward.com.au/pfod/ESP8266/GPIOpins/ESP8266BootOptions.jpg" width="800">

This essentially leaves six GPIO pins completely free for general use.

This limited number of pins initially presented some issues to me as I  considered my project design, where, after iterating through a number of ideas, I still required a total of seven GPIO pins for this project to:    

1.   Read at least two thermistors into the single ADC (solution:  multiplexing, at the cost of using two GPIO pins);

2.   Connect to a 16x2 LCD display (solution: I2C, requiring another two GPIO pins); and

3.   Have some sort of means for LCD menu control and data entry (solution: rotary encoder with button switch, requiring an additional three GPIO pins)

 
At the end of the day, finding seven available pins required that I re-use two of the pins that are initially required for startup (GPIO0 and GPIO2).  I discovered the solution in this useful blog post:
[ESP8266_01 Pin Magic](http://www.forward.com.au/pfod/ESP8266/GPIOpins/ESP8266_01_pin_magic.html) where the author showed how GPIO0 and GPIO2 could be used for *both* start-up functions and subsequently also the I2C bus lines.  A similar solution is also discussed in this 
[Instructable](https://www.instructables.com/id/How-to-use-the-ESP8266-01-pins/).  
 

**I2C Design Note:** Before using I2C, pins for SDA and SCL need to be set (defined) on the ESP module by calling `Wire.begin(int sda, int scl)`, i.e. `Wire.begin(0, 2)`, else they default to pins 4(SDA) and 5(SCL).  Reference: [ Esp8266 Arduino Core Documentation - I2C (Wire Library)](https://arduino-esp8266.readthedocs.io/en/latest/libraries.html#i2c-wire-library) 


