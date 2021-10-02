## 3.2 PowerReg Module - 5V to 3.3V conversion and regulation

*to be written*

topics:  max current, LDO voltage drop headroom, cap filtering

#### Power Filtering ####
It is well documented that the ESP8266 is power hungry with potential high current draws (300 to 500mA) plus is sensitive to power fluctuations which can cause chip resets or other problems.  Additionally, the analog thermistors and ADC are easily impacted by noise.

To mitigate this, I've chosen to add a "power input filtering subcircuit" that I came across [here](http://playground.arduino.cc/ComponentLib/Thermistor4) which consists of an axial inductor in series with a small resistor followed two capacitors in parallel.  This [Lowpass RLC Filter](https://en.wikipedia.org/wiki/RLC_circuit) configuration is intended to filter out high frequency noise and stabilise voltage fluctuation.  Basically the inductor blocks AC and the two capacitors shunt higher frequency noise to ground.  One Arduino forum member suggests the very small 1-10 ohm resistor (RP) in the RLP filter is unnecessary as the inductor choke has enough resistance on its own.  **To Do: measure inductor resistance on DMM**

Given the stepdown LDO regulator already has smoothing capacitors built into the modules, this level of filtering is probably overkill.  

**To Do: Decide whether to drop additional filtering**

![Power Filtering Circuit](https://playground.arduino.cc/uploads/ComponentLib/Thermistor4_Schematic/index.png) 



