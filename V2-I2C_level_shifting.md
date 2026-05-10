# I2C design considerations


The ADS115 ADC and the INA226 current monitor are both [**I2C**](https://en.wikipedia.org/wiki/I2C) (two wire) devices.  The I2C communication protocol allows the ESP32 master to control multiple I2C slave devices, like the ADS1115 and INA226, using only two pins.

I2C operates in open drain mode and requires pull-up resistors on the two I2C lines so that slave devices can pull the lines low.  Typically, 10k ohm resistors are used to provide the required (weak) pull up and to minimise current consumption.

## Level Shifting

With dual voltage rails, the key issue is to protect the 3V3 ESP32 from over-voltage as the pins are definitely not 5V tolerant (unlike the ESP8266 used in ver1, which did have 5V tolerant pins).  Typically a bidirectional voltage level shifting circuit is used to translate voltages where required.

The cloudSmoker_v2 device has both 5V and 3V3 power rails:
  * ESP32: requires 3V3 (5V intolerant) 
  * ADS115:  can be powered by either 3V3 or 5V rail but greater resolution (mV per sample) if powered by 5V rail
  * User interface:  
      * display powered at 5V (but chosen device is 3V3-5V compatible based on driver board circuitry) 
      *  rotary encoder switch powered at 3V3
  * INA226A current monitor:  will monitor the 5V power bank current consumption but chip will be powered at 3V3 allowing signals to be at 3V3 level.

Consequently, only the ADS1115 ADC I2C SDA / SCLK lines require level shifting.

Level shifting is accomplished by a bidirectional voltage shifter circuit based on a BSS138 mosfet was used to translate voltages between 5V ADS1115 slave and the 3V3 



# BOM Optimization: I2C Pull-up Consolidation

## 1. Component Standardization
* **Standardized Value:** 5.1kΩ (1% or 5% tolerance).
* **Application 1 (USB-C):** CC1/CC2 pins on the **GT-USB-7010A5V** connector to satisfy the USB-C Downstream Facing Port (DFP) / UFP identification standard.
* **Application 2 (I2C):** SDA and SCL pull-ups on the 3.3V logic domain (replacing the previous 4.7kΩ/10kΩ recommendation for R13).

## 2. Technical Justification
* **Bus Timing:** A 5.1kΩ resistor provides nearly identical rise times to a 4.7kΩ resistor. It ensures the bus reaches the logic-high threshold quickly enough for Fast-Mode (400kHz) operation even with the added capacitance of the **INA226** and **BSS138** FETs.
* **Current Consumption:** Switching from 4.7kΩ to 5.1kΩ slightly reduces the current draw when the bus is pulled LOW (from ~0.70mA to ~0.64mA per line), which is a minor benefit for power efficiency.
* **BOM Efficiency:** By standardizing on 5.1kΩ, the project reduces the number of unique resistor values, simplifying purchasing and assembly without sacrificing signal integrity in the "Analog Sanctuary."

## 3. Implementation Check
* **3.3V Side:** Use 5.1kΩ for all pull-ups connected to the ESP32-C3 I2C pins.
* **5.0V Side:** You may also use 5.1kΩ on the drain side of the BSS138 level shifter (the **ADS1115** side) to further consolidate the BOM, as 5.1kΩ is a perfectly valid pull-up for 5V logic.