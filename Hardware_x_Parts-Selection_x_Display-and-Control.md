### 2.7 Display and Control

#### 2.7.1 LCD Display

A 16 character by 2-row (1602) backlit LCD is used to display temperatures values or setup menu entry parameters.  The LCD unit is configured for I2C serial bus communications to minimise required pin connections.  
<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/lcd_1602.jpg?raw=true">

_Features_ <br>
* Backlight (White character on Blue background) <br>
* Supply voltage: 5V <br>
* Size: 82x35x18 mm <br>
* I2C 450 kHz; Fixed address is 0x27 <br>
* fine Phillips screwdriver required for contrast adjustment

"Almost all alphanumeric LCDs on the market are driven by the Hitachi HD44780 or compatible chipset, regardless of their size. The HD44780 takes care of "drawing" the characters on the LCD display, based on commands it receives from a host microprocessor over a 10-pin I/O bus." 

Ref: http://blog.shahada.abubakar.net/post/connecting-a-20x4-hd44780-lcd-with-ywrobot-lcm1602-iic-v1-piggyback-i2c-gpio-expander-to-my-raspberry-pi

Employing an I2C compatible LCD device makes a handy solution to minimise pin requirements.  The 1602 module used was chosen because it has an I2C backpack based on the Philips PCF8574T I2C GPIO Expander, which facilitates communication on a 3-pin I2C bus (which can be shared by many devices). 

#### 2.7.2 Rotary Encoder KY-40 module

A [KY-40 rotary encoder module](https://www.handsontec.com/dataspecs/module/Rotary%20Encoder.pdf) was chosen as simple interface to the microntroller to facilitate tasks such as changing setting values. The module provides an indication of how much the knob has been rotated and the direction of rotation plus it is also integrated with a pushbutton switch. These cheap modules are notorious for inaccurate readings due to contact bounce; however paired with the right library ([newEncoder](https://github.com/gfvalvo/NewEncoder) which uses a state table approach to flawlessly software debounce the module), the KY-40 is quite effective and low cost.

<p align="center"><img src="https://static.wixstatic.com/media/e0fcf6_062c86bbed6d42389d938258eacde62d~mv2.png/v1/fill/w_360,h_307,al_c/e0fcf6_062c86bbed6d42389d938258eacde62d~mv2.png"></p>



#### 2.7.3 Bidirectional 3.3V <-> 5V level shifter
The major issue with using a 3.3V microcontroller like the ESP8266 is that some periphials are better powered by 5V.  For example, the LCD display shown above is better powered by 5V while the majority of the circuit elsewhere is 3.3V.  Powering the 5V LCD is not an issue given the CloudSmoker already has a ready 5V power rail direct from the 5V battery bank power source.  

From statements made by Espressif, maker of the ESP8266, it appears that the ESP8266 pins are 5V tolerant although this is not explicitly documented on the datasheet.  If necessary, a low cost bidirectional level shifter module can be used on the SCA and SCL lines of the I2C bus to ensure that the serial interface signals do not cause issues,.

Although level shifting is certainly the safest approach from a reliability standpoint, I ran into no issues during breadboard testing without the level shifter, having the 5V powered LCD or ADS1015 ADC directly connected to the 3.3V ESP8266 pins.  Consequently, I decided to drop the level shifter from the final design.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/2-CH%20Logic%20Level%20Converter.jpg?raw=true">



