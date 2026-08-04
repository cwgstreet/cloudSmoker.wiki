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
  
*    **Low-Value Resistor (e.g., \(1\ \Omega\) to \(10\ \Omega\)** - converting the filter into a CRC filter, basically an RC low pass filter with an extra input cap

It seemed good practice to design in a simple low cost backup if issues later present themselves.  

## 3V3 Rail