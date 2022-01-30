### 2.3 Power Source / Conditioning

#### 2.3.1 Battery
I plan to use a Jackery Giant+ 5V battery bank that I already own and have successfully used for other projects such as powering a dew heater for Milky Way star photography.  The (nominal) 1200 mA-hr Jackary Giant+ has both 5V 1A and 2.1A USB jack outputs.  I previously built a power cable that I will reuse which has a male USB power jack on one end, a 2A inline fuse and a male DC power jack on the other end.

The Jackery Giant+ has an auto power-off feature designed to conserve the battery life.  Given this project does not require a constant power draw, if left as-is, this feature would make this battery unsuitable as the battery would power off between temperqture measurements.  However, I have built a low-duty cycle oscillator designed to plug into one of the USB ports and defeat the battery's auto-off circuitry.  See [Low Duty Cycle 555 Oscillator](https://github.com/cwgstreet/Low-duty-cycle-555-oscillator) for details. 

<img src="https://i2.wp.com/gearguide.info/wp-content/uploads/2014/10/Jackery-Giant-Port.jpg?ssl=1" width="400">

#### 2.3.2 Step-down power conversion ####
Although the adaptor plate has pads to solder on a simple AMS voltage regulator, I chose to purchase a  [step-down converter](http://www.ebay.com.au/itm/301980725005?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT) module that will take my 5V battery down to the 3.3V required by the ESP8266.  

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/AMS1117%20Step%20down%20module%20front-back.jpg?raw=true" width="400">

The step-down module is based on a low dropout regulator (LDO) approach using an AMS1117-3.3 LDO Chinese clone.  As such, it is not as efficient as a true buck module where power is stored in an Inductor.  Nevertheless, given the the small required voltage drop (5V -> 3.3V), the wasted energy as heat will be small.  This step-down module has power filtering capacitors built in as well as a power-on LED.

The schematic below shows the basic configuration of this module except the module I have does not have separate input and output headers.  If necessary, the LED and associated current limiting resistor (marke R1 = 1k ohm) can be removed to further power drain on the battery.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/AMS1117%20Step%20down%20module%20schematic2.png?raw=true" width="500">






