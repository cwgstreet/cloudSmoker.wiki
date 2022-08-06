### 2.3 Power Source / Conditioning

#### 2.3.1 Battery
I had planned to use a Jackery Giant+ 5V battery bank that I already own and have successfully used for other projects such as powering a dew heater for Milky Way star photography.  The (nominal) 1200 mA-hr Jackary Giant+ has both 5V 1A and 2.1A USB jack outputs.  I previously built a power cable that I will reuse which has a male USB power jack on one end, a 2A inline fuse and a male DC power jack on the other end.

The Jackery Giant+ has an auto power-off feature designed to conserve the battery life.  Given this project does not require a constant power draw, if left as-is, this feature would make this battery unsuitable as the battery would power off between temperature measurements.  However, I have built a low-duty cycle oscillator designed to plug into one of the USB ports and defeat the battery's auto-off circuitry.  See [Low Duty Cycle 555 Oscillator](https://github.com/cwgstreet/Low-duty-cycle-555-oscillator) for details. 

<img src="https://i2.wp.com/gearguide.info/wp-content/uploads/2014/10/Jackery-Giant-Port.jpg?ssl=1" width="300">

Once, the prototype was constructed, I realised that the Jackery powerbank was far too large and overkill for this project.  The cloudSmoker only draws ~350mA peak, meaning that a much more compact Moki brand, 5,000 mAh powerbank could power this for a minimum of 10 hours. <br>
`(5000 mAh * 3.7V / 5V) / 350mAH = 10.5 hrs`  <br>
*manufacturer stated Powerbank capacity is based on cell voltage (nominal 3.7V) and must be corrected for output voltage*

Actual average cloudSmoker current draw is far less than peak draw and, in practice, I used less than 20% of the Moki powerbank's charge over an 11-hour period.  Given I had ample power for a long cook, I dropped my plans for implementing low power sleep on the ESP8266 which also had the advantage that I no longer had to defeat the powerbank's auto-off features.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/7f30fd1c4b10b7e184a5b00716286e9a398dfc22/Images/Cook%20Images/uncooked-brisket.JPG" width="400">


#### 2.3.2 Step-down power conversion ####

:warning: For PCB version, not required foe nodeMCU / veroboard version which already has a step-dowmn module <br>

Although the adaptor plate has pads to solder on a simple AMS voltage regulator, I chose to purchase a  [step-down converter](http://www.ebay.com.au/itm/301980725005?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT) module that will take my 5V battery down to the 3.3V required by the ESP8266.  

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/AMS1117%20Step%20down%20module%20front-back.jpg?raw=true" width="400">

The step-down module is based on a low dropout regulator (LDO) approach using an AMS1117-3.3 LDO Chinese clone.  As such, it is not as efficient as a true buck module where power is stored in an Inductor.  Nevertheless, given the the small required voltage drop (5V -> 3.3V), the wasted energy as heat will be small.  This step-down module has power filtering capacitors built in as well as a power-on LED.

The schematic below shows the basic configuration of this module except the module I have does not have separate input and output headers.  If necessary, the LED and associated current limiting resistor (marke R1 = 1k ohm) can be removed to further power drain on the battery.

<img src="https://github.com/cwgstreet/cloudSmoker/blob/main/Images/AMS1117%20Step%20down%20module%20schematic2.png?raw=true" width="500">






