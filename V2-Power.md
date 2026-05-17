# Board Power

Rather than include an internal battery, cloudSmoker is designed to be powered through the USB connector from an external commercially available 5V Power Bank.  This avoids the added complexity of charging and battery management circuitry.

In my case, I use a Nitecore NB10000 10,000 mAh Power Bank to power the barbeque monitor.  In practice, I found that the Nitecore power bank was more than ample to power a long 14+ hour cook with cloudSmoker_ver1.  In fact, I occasionally used a smaller 5,000 mAh power bank successfully.

The electronic components within cloudSmoker are predominantly 3V3 to 5V compatible, with the exception of the ESP32 C3 WROOM 2U module which is strictly 3V3 (5V intolerant), therefore requiring power regulation of the incoming 5V to create a 3V3 rail.  

Although I could have run the entire board at 3V3, I decided to design a dual 5V / 3V3 rail for the following reasons:
* increased ADS1115 ADC measurement resolution if I run the analog thermistor section off 5V, albeit voltage level shifting is required for the I2C lines into the 5V intolerant ESP32 pins
* running predominantly only the ESP32 microcontroller at 3V3 reduces the load and thermal dissipation requirements for the power regulation LDO.  The ESP32 can be quite power hungry during wifi transmissions with power spiking up above 400 mA.    
   *     

