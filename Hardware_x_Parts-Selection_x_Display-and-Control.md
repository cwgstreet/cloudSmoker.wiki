### 4.6 Display and Control

#### 4.6.1 LCD Display

A 16 character by 2-row (1602) backlit LCD is used to display temperatures values or setup menu entry parameters.  The LCD unit is configured for I2C serial bus communications to minimise required pin connections.  
<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/lcd_1602.jpg?raw=true">

_Features_ <br>
* Backlight (White character on Blue background) <br>
* Supply voltage: 5V <br>
* Size: 82x35x18 mm <br>
* I2C 450 kHz; Fixed address is 0x27 <br>
* fine Phillips screwdriver required for contrast adjustment

"Almost all alphanumeric LCDs on the market are driven by the Hitachi HD44780 or compatible chipset, regardless of their size. The HD44780 takes care of "drawing" the characters on the LCD display, based on commands it receives from a host microprocessor over a 10-pin I/O bus." 

Ref: http://blog.shahada.abubakar.net/post/connecting-a-20x4-hd44780-lcd-with-ywrobot-lcm1602-iic-v1-piggyback-i2c-gpio-expander-to-my-raspberry-pi

Employing an I2C compatible LCD device makes a handy solution to minimise pin requirements.  The 1602 module used was chosen because it has an I2C backpack based on the Philips PCF8574T I2C GPIO Expander, which facilitates communication on a 3-pin I2C bus (which can be shared by many devices). 



#### 4.6.2 Bidirectional 3.3V <-> 5V level shifter
The major issue with using the LCD display shown above is that it requires 5V while the majority of the circuit elsewhere is 3.3V.  Powering the 5V LCD is not an issue given the CloudSmoker already has a ready 5V power rail direct from the 5V battery bank power source.  

Although unclear, it appears unlikely the ESP8266 pins are 5V tolerant.  Therefore, to ensure that the serial interface signals do not cause issues, a low cost bidirectional level shifter module is used on the SCA and SCL lines of the I2C bus.

<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/2-CH%20Logic%20Level%20Converter.jpg?raw=true">



