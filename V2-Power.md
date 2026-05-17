# Board Power

Rather than include an internal battery, cloudSmoker is designed to be powered through the USB connector from an external commercially available 5V Power Bank.  This avoids the added complexity of charging and battery management circuitry.

In my case, I use a Nitecore NB10000 10,000 mAh Power Bank to power the barbeque monitor.  In practice, I found that the Nitecore power bank was more than ample to power a long 14+ hour cook with cloudSmoker_ver1.  In fact, I occasionally used a smaller 5,000 mAh power bank successfully.

The electronic components within cloudSmoker are predominantly 3V3 to 5V compatible, with the exception of the ESP32 C3 WROOM 2U module which is strictly 3V3 (5V intolerant), therefore requiring power regulation of the incoming 5V to create a 3V3 rail.  

#### Dual Rail System
Although I could have run the entire board at 3V3, I decided to design a dual 5V / 3V3 rail for the following reasons:
* increased ADS1115 ADC measurement resolution if I run the analog thermistor section off 5V, albeit voltage level shifting is required for the I2C lines into the 5V intolerant ESP32 pins
* reduced power regulation load and thermal dissipation requirements.  The ESP32 can be quite power hungry during wifi transmissions with power spiking up above 400 mA (continuous average power draw of ~120mA).    
    *   LDO power regulators reduce voltage basically by converting it to heat.  A worst case instantaneous power draw of 800 mA would require thermal dissipation of ~1.4 W (P= I*V = 0.8 * 1.7), which is significant.  Even using more relevant (for thermal heating) average continuous power draw of say 250 mA would be over 4W, which is manageable but still significant.  Running a dual rail system, significantly reduces the load on the LDO power regulator and makes thermal management design much easier.

    * Furthermore, the reduced maximum current requirements on the LDO opens up a wider choice of LDO power regulators.  I initially designed the circuit using the suboptimal AMS1117-3.3 LDO as this is the only LDO offered by JCLPCB as a basic part (no additional assembly fees).  The  AMS1117 maximum current is insufficient to power the full board if a single 3V3 rail was used, necessitating a dual rail system to reduce the LDO load.  During board review, I decided the AMS1117 limitations / risks were not worth the cost savings so I made the decision to swap this for a more contemporary and superior TVL767 power regulator.  

