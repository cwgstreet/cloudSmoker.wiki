## 3.5	Schematic 


### 3.5.1 Overview
The complete set of KiCad project files (schematic, board, etc.) are available within the [/hardware/KiCad](https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/tree/master/Hardware/KiCad) directory.  I've also included pdf versions in the event that you are not a KiCad user.

In summary, the circuit schematic is arranged hierarchically, with the following blocks
    
1. **Overview / Power** - 5V battery in; use stepdown buck module to get 3.3V power rail; power conditioning
 
2. **Microcontroller / Wifi** - ESP8266-07 module set up with a) tactile momentary buttons for reset / flash mode, b) deep sleep capabilities, c) FTDI programming flash header and d) necessary pull-up / pull-down resistors and capacitors for stable operations

3. **Temperature** - thermistor jacks, associated thermistor bias resistor voltage divider, LM358 op-amp for voltage scaling / voltage follower (eg a high impedance buffer) and multiplexing between thermistor probes using 4066B quad bilateral switch.

4. **Display / Control** - 16x2 LCD, rotary encoder and logic level shifter

### 3.5.2 Schematic drawings

Insert Image files for schematic
