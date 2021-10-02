### 3.3.3 Level Shifting & Buffering

#### Voltage scaling for ADC input requirements
After selecting the bias resistor in the thermistor voltage divider to optimise the sensitivity of the thermistor measurement over the temperature ranges of interest, the overall output voltages are expected in the 1.1 to 3.1V range.  

However, the ESP8266 10-bit ADC nominally only accepts 0-1V range (reference:  [ESP8266 Datasheet](https://cdn-shop.adafruit.com/product-files/2471/0A-ESP8266__Datasheet__EN_v4.3.pdf)). 

Measurements (by DMM) made by Dave [here](https://internetofhomethings.com/homethings/?p=530), suggested the ADC ranges 0.15-1.15V, although I have some concerns that his approached biased the voltage measurement leading to the small offset.  More [accurate measurements here](http://www.esp8266.com/wiki/lib/exe/fetch.php?media=essp8266_adc.pngg), using a Labjack U12, basically confirmed the 0-1V ADC range, with actual measurements spanning 0.05-1.05 before becoming clipped as they exceeded the ADC range.

Based on this, I chose to scale the voltage to 0.05 - 1.05V range for my application.

The simplest and perhaps most common way to scale the voltage would be to use another voltage divider.  Alternatively, you can also scale the voltage using an active approach with an OpAmp; specifically, a modified non-inverting amplifier that provides the dual benefits of both voltage level shifting and (high impedance) buffering.  

#### OpAmp Level Shifter / Buffer Design Verification

Examples of OpAmp level shifting circuits are found [here](https://internetofhomethings.com/homethings/?p=530) and [here](http://www.esp8266-projects.com/2015/06/mailbag-arrival-acs712-current-sensor.html/).  

As OpAmps are new to me, I spent some time learning about them and seeking to verify my design using LTSpice - see simulation results below.   [Non-Inverting Op-Amp Resistor Calculator ](http://www.daycounter.com/Calculators/Op-Amp/NonInverting-Op-Amp-Resistor-Calculator.phtml) was also a useful resource.


<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/non-inverting%20opamp%20level%20shifter.jpg?raw=true">

*Image: LTSpice Simulation of OpAmp Level Shifter / Buffer circuit (Blue line = Input voltage, Green Line = Level shifted Output Voltage)*




#### Single (power) supply design considerations
Op Amps are commonly powered with a split or dual rail power supply.  This isn't overly practical for my battery powered application so I opted for a single supply design (+5V to 0V ground).  I found this reference helpful on [Avoiding Op-Amp Instability Problems In Single-Supply Applications](https://www.analog.com/en/analog-dialogue/articles/avoiding-op-amp-instability-problems.html)