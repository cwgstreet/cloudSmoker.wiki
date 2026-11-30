# Board Power

### Power Input
Rather than include an internal battery, cloudSmoker is designed to be powered through the USB connector from an external commercially available 5V Power Bank.  This avoids the added complexity of in-project charging and battery management circuitry.

In my case, I use a Nitecore NB10000 10,000 mAh Power Bank to power the barbeque monitor.  In practice, I found that the Nitecore power bank is more than ample to power a long 14+ hour cook with cloudSmoker_ver1.  In fact, I occasionally used a smaller 5,000 mAh power bank successfully.

The electronic components within cloudSmoker2 are predominantly 3V3 to 5V compatible, with the exception of the ESP32 C3 WROOM 2U module which is strictly 3V3 (5V intolerant), therefore requiring power regulation of the incoming 5V to create a 3V3 rail.  

### Dual Rail System
Although I could have run the entire board at 3V3, a dual 5V / 3V3 rail design was incorporated for the following reasons:
* **Increased ADC measurement resolution** - running the analog thermistor section off 5V provides higher resolution (greater mV/ADC bit), albeit voltage level shifting is required for the I2C signal lines between the ADC and the 5V intolerant ESP32 pins
* **Reduced power regulation load**  The ESP32 can be quite power hungry during WiFi transmissions with power spiking up above 400 mA (versus continuous average power draw of ~120mA).   
* **Improved Thermal management:**
    *   LDO power regulators reduce voltage basically by converting it to heat.  A worst case instantaneous power draw of 800 mA would require thermal dissipation of ~1.4 W (P= I*V = 0.8 * 1.7), which is significant.  Even using more relevant (for thermal heating) average continuous power draw of say 250 mA would be over 4W, which is manageable but still material.  Running a dual rail power system, significantly reduces the load on the 3V3 LDO power regulator and simplifies thermal management design.

* **Greater regulator choice**
  * Reducing the LDO maximum current requirement opens up a wider choice of LDO power regulators.  The circuit was initially designed using the somewhat antiquated, and definitely suboptimal, AMS1117-3.3 LDO as this is the only LDO offered by JLCPCB as a _**Basic**_ part (no additional assembly fees).  However, the  AMS1117 maximum current is borderline insufficient to power the full board in a single 3V3 rail case, necessitating a dual rail system to reduce the 3V3 LDO load.  Note that during subsequent board reviews, it was decided that the AMS1117 limitations / risks were not worth the cost savings so a decision was made to swap this for a more contemporary and superior TI TVL767 LDO power regulator device, despite the _**extended**_ part assembly fees. 

