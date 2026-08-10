# Power Regulation

## 5V Rail

The 5V rail is directly provided by a commercial 5V Power Bank through the USB-C connection, presumably as lower lithium battery voltage is regulated through boost switching power regulation circuitry.  

### Pi Filter
Based upon a _Phil's Lab_ circuit design video, I decided to include a [Pi Filter](https://emobility.academy/term/what-is-a-pi-filter/) footprint immediately following the ESD protection / TVS diode on the USB-C input. 

A Pi Filter  is a simple three-component filter circuit to reduce ripple and high frequency noise,  providing stable voltage to sensitive downstream electronic components.  

By placeholder footprint, I put in a compact placeholder design so that if I later discover that I have a power quality issue, I can easily add enhanced filtering.  The initial filter placeholder consists of two 0.1mF caps to ground seperated by a zero ohm resistor.  These are all 0603 and packages that lay out in a compact rectangle footprint.  

As initially populated with the separating zero-ohm resistor, the filter does not function as a Pi Filter but simply as a gentle capacitive filter to remove high frequency switching noise; the zero ohm resistor acts like a wire so the two parallel capacitors simply combine (Ctotal = C1 + C2). 

However, if noise or ripple problems are later identified, the zero ohm resistor can be desoldered and replaced with a 

*    **Ferrite Bead** - converting the filter into a high frequency low pass CLC filter, blocking high frequency noise while letting DC flow cleanly;
  
*  **Low-Value Resistor** (e.g., 1 Ω to 10 Ω) - converting the filter into a CRC filter, basically an RC low pass filter with an extra input cap

It seemed good practice to design in a simple low cost power filtering backup if issues later present themselves.  

## 3V3 Rail

The 3V3 power rail is converted from the 5V input using a TI TLV76733DGNR LDO regulator.  This higher end 1A LDO is well suited to providing stable 3V3 power to the ESP32 microcontroller:

*  Excellent Noise Rejection (PSRR): Boasts a Power Supply Rejection Ratio of 70 dB at 1 kHz and 46 dB at 1 MHz. It is highly effective at filtering out the high-frequency switching noise common to USB power lines and buck converters

* high current capacity of 1A, well above the cloudSmoker2 400mA [Power Budget](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Power_regulation) peak draw

* integrated safety features - Built-in 500-µs soft start prevents massive inrush currents from collapsing the USB rail, while fold-back current limiting and thermal shutdown protect the IC microcontroller 

* easy stabilisation with bulk standard ceramic capacitors 

* although minimal importance to this project due to surplus power bank capacity, the low quiescent current, 50 µA of typical operating current and only 1.5 µA in shutdown mode, means longer battery life. 

The main negatives with this LDO are 

* like all LDO's, thermal management must be adequately planned for and requires proper heat sinking thermal design on the pcb

* the 8-pin HVSSOP package is not overly hobbyist soldering friendly but this is a non-issue given design up front for contract board assembly 


### Status LEDs

To help with board bring up and troubleshooting, I added status LEDs for both the the input 5V and output 3V3 sides of the LDO. Once the board function is verified, these LEDs are surplus and a minor addition power draw.  Despite cloudSmoker2's large power bank supply, I added solder jumpers below each LED so that, if desired, the jumper can be cut to disable the LEDs to further reduce the power supply.  This might be handy if a user wanted to modify the design for an internal battery where minimal power draw becomes more critical. 

