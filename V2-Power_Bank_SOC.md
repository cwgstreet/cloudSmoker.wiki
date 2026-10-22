# Power Bank State of Charge Monitoring

---
:warning: This page is a duplication of previous page.  Check, update and delete one
---

## Background
In cloudSmoker1, I used an ADC channel to monitor the incoming Power Bank voltage as (what I thought was) a rough measure of State of Charge (SoC) of the power bank.  This was done despite recognising that voltage is a poor proxy for power bank SoC as lithium battery voltages have a very flat discharge curve. The flat curve ranges from fully charged (~4.4V) to fully discharged (3.1V, where the battery management system will disable battery to prevent over-discharge battery damage), with a full discharge range of little over 1V.    Nevertheless, it was thought at the time that monitoring this voltage range might provide some visibility into the Powerbank State of Charge.

During the ver2 design review, it became apparent that this approach would not / did not work at all! 😲

The cloudSmoker1 design neglected to consider that, on a commercial 5V power bank, the lithium battery voltages must be boosted to 5V through a boost switching power regulation circuit.  So, in practice, the power bank will provide a completely stable 5V output across the powerbank's full state of charge, as the internal LiPo batteries discharge until a safety limit is reached and the internal battery management system cuts the power.  So even though cloudSmoker1 measured the input battery voltage, it simply maintained a constant 5V until the battery cuts out, making this approach completely useless to monitor the power bank SoC.

## cloudSmoker2 Solution - Coulomb Counting

A functional solution to this is Coulomb Counting - basically measuring and tracking the electrical charge leaving the Nitecore power bank.  

Integrated smart "fuel gauge" chips do exist that accurately track and model battery physics to determine SoC.  However, A fuel gauge chip on the cloudSmoker PCB, downstream of the power delivery USB port, will only see a completely flat 5V voltage, same as the rough input voltage measurements in ver1.  A downstream fuel gauge simply cannot measure the internal cell voltage or count the coulombs inside the power bank, making it blind to the true power bank SoC.

The cloudSmoker2 solution is to count coulombs as they enter the board through the USB-C power delivery using an I2C INA226 chip, which is basically a 16-bit ADC that can accurately measure current and bus voltage through a shunt resistor.  Unlike a more sophisticated fuel gauge chip which perform all the complex computations on the chip, the INA226 simply takes accurate measurements but the calculations and tracking must be done through firmware on the ESP32.  

Downsides of this approach are
* increased computational load on the ESP32 as the microcontroller must query the INA226 at exact intervals, perform computations and keep a running total in memory
* computational totals are lost if the ESP32 goes into deep sleep, resets or if the power is disconnected 
* The system has no way of knowing the initial battery SoC.  It only knows how much current has passed the shunt resistor; the starting charge basis must be provided so that remaining charge can be estimated

However these downsides can be managed:
1) ESP32 is computationally capable to meet the coludSmoker2 demands,
2) The power bank provides far more power than required so deep sleep is unnecessary,
3) The coloumb counting total can be periodically written to the IoT dashboard and retrieved if the system is interrupted, and 
4) Starting battery SoC (for example, full 10,000 mAh) can be user-provided at cook setup or assumed if not provided.

### Shunt Resistor Selection

The INA226 measures voltage through a shunt resistor that has low thermal drift and a specified maximum current limit before the internal ADC is saturated.  

Based on available basic JLCPCB parts and datasheet analysis, a suitable 100 mOhm shunt resistor was selected in a large 2512 package which helps minimise thermal drift. 

#### Voltage / Current analysis
The TI datasheet specifies a maximum shunt input voltage of 81.92 mV.  As such, the maximum measurable current is 81.92mV/0.1 Ohm = 819.2 mA which is well above the peak 450mA power draw [estimated for this board](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Power_regulation).


####  Power Dissipation 

Power dissipation ($P = I^2 \times R$) with the selected 100 mΩ ($0.1\text{ }\Omega$) shunt resistor:  $$P = (0.45\text{ A})^2 \times 0.1\text{ }\Omega = \mathbf{0.02015\text{ W}} \approx \mathbf{0.02\text{ W}}$$

#### Design Verification:
* Resistor Power Rating: 2 Watts (2512 SMD package)
* Calculated Peak Dissipation: 0.02 Watts 
* Safety Margin: >130x overhead

Self heating is completely negligible and prevents thermal resistance drift, ensuring the INA226 will maintain accuracy.



