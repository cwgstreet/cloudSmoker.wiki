#### 3.3.4 Multiplexing with the CD4066 Quad bilateral switch ###

A simple quad bilateral switch was used to multiplex the two thermistors temperature probes into the single ADC pin available on the ESP8266.

The CD4066 switch is "active high"; basically, the switch is turned on (closed) when a high signal is sent down the Control line.  Consequently, all switch control lines are pulled low so to ensure the default state is off.

One potential problem is that the ESP8266 can experience an initial high state during boot for ~300 ms due to the internal pull-ups.  Managing this problem was discussed in a thread [GPIO12-14 high initial state during boot](http://www.esp8266.com/viewtopic.php?f=13&t=951&start=4):

>Most microcontrollers behave this way due to internal pullups on IO pins - 
The typical way we handle this case where your output device is active-high, and can't tolerate the glitch, is to put a *stronger* external pulldown on the lO line. <br><br> 
Typically the internal pullups are pretty weak, in the 80-150K range -
The pullup value is usually given in the datasheet, but its not listed in the ESP-8266 summary datasheet that I found. <br><br>
However they do mention a "hold" function that requires 5uA to override, and that GPIO maximum output current is 12mA;
So a pulldown current of up to ~ 1-2mA would be safe to use - i.e. in the ballpark of 3.3 kohm @3.3V should do the trick. <br><br>
Putting large capacitors on IO lines is not generally not recommended, as this can cause high peak currents on those IO when they switch, make edge rates very slow, and cause EMI / latch-up issues later on -
so not good for reliability 


#### Multiplexing with the CD4066 Quad bilateral switch ###



##### Maximum pin current #####


**Move this to correct section on I2C** <br> 

The maximum I2C speed is approximately 450kHz.

Current limiting resistors of 470 ohms are used on both the SDA and SCL lines of the I2C bus to protect the ESP8277 GPIO-O and GPIO-2 pins (12mA max / 6 mA recommended, per datasheet); therefore
 

<math display="">
    <mi>V</mi>
    <msubsup><mi>R</mi> <mi>current limiting</mi> <mi></mi></msubsup>
    <mo>=</mo>
    <mi>I</mi>
</math>

*where* <br> 
ESP8266 voltage = 3.3V, and  <br>
R of current limiting resistor = 470 ohms (see schematic)

V/R = I = 3.3/470 = 7 mA (<12 mA permissible)



#### 5.5 


