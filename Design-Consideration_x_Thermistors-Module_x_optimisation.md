### 3.3.2 Thermistor Sensitivity Optimisation

Thermistors don't directly measure temperature; instead there is a  correlation between temperature and the change in the thermistor's resistance.  The Maverick brand temperature probes used in this project employ NTC (negative temperature correlated) thermistors whereby the resistance of the thermistor decreases with increasing temperature.  Consequently, the usual measurement practice is to set up a voltage divider where the output voltage between the thermistor and a bias resistor is fed to the ESP8266's 10-bit ADC, converted to a binary number which the microcontroller sketch (code) then uses to convert to temperature. 

A typical low temperature measurement practice in setting up the thermistor voltage divider is to select a bias or reference resistor value that has a similar resistance to the thermistor at room temperature, referred to as the R25 value.  However, this is not optimum for high temperatures such as measuring BBQ temperature ranges.  A challenge with thermistors is that they are non-linear over the full scale of measurement range, where the voltage only approaches more linear behaviour over a subset of the temperature measurement range.

Given the more linear behaviour occurs across a narrow ~80 deg C temperature range, the temperature probe sensitivity must be optimised to shift the near-linear section across the desired measurement range through careful selection of the voltage divider bias resistor. 

<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/Thermistor%20voltage%20divider.jpg?raw=true">

*Image: Thermistor Voltage Divider - note presence and placement of the Bias Resistor*

<br>
The following details this optimisation process.


#### Maverick Probe Characterisation
In order to optimise the thermistor, one must first characterise the temperature probe thermistor resistance response over a wide temperature range or, even better, have the manufacturer's datasheet which typically provides the necessary information.  

No datasheet was provided with the retail Maverick brand replacement ET-732 / 733 temperature probes I bought through Amazon but I crossed my fingers and contacted Maverick Customer Service asking them if they would provide me a copy.  Much to my surprise, they sent me a scan of the thermistor datasheet which I imported into a spreadsheet:  the pdf copy of the datasheet can be found [here](https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Hardware/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf).  Well done on excellent customer support, Maverick!

From the datasheet, we learn that Maverick uses a Semitek Ishizuka Electronics Corporation model GT-2 thermistor in these probes.  There are a couple items of note to be found in the datasheet

* R25 = 1,000k ohms (ie. 1M ohms or 1,000,000 ohms) - this is a much greater R25 resistance than many of the typical 10k ohm retail temp probes out there 
* reasonably low dissipation factor of ~0.6 mW/deg C 

Both of these are correlated as the higher R25 value thermistor reduces self-heating errors which is confirmed by the relatively low dissipation factor (which is commonly in the range of 2 mW/deg C for 10K ohm thermistors).

Following is a plot of resistance vs temperature for the Maverick (Semitek) thermistors.


<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/Semitek%20GT-2%20thermistor%20res%20vs%20temp.jpg?raw=true" >

*Image: Thermistor Resistance vs Temperature (per datasheet)*



#### Semitek Thermistor Sensitivity
As detailed above, the temperature probe sensitivity can be optimised over the target temperature range through careful selection of the voltage divider resistor.

I chose to use my 3.3V power rail for the thermistor module as the lower voltage will increase the voltage sensitivity measurement in the 10-bit ADC.  ***Additionally, using the same reference voltage as the ADC... (finish)*** 

Building on Jason Sach's fantastic article [Thermistor signal conditioning: Dos and Don'ts, Tips and Tricks](https://www.embeddedrelated.com/showarticle/91.php), I calculated the voltage divider output voltage for a range of resistor values and plotted this versus temperature.

<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/Maverick%20probes%20volt%20div%20output.png?raw=true">

*Image: Voltage Divider Output vs Temperature for Range of Bias Resistors*

As observed in the plot, the thermistor sensitivity is poor over the higher and lower temperatures where the curve flattens out but most sensitive where the curve is steepest.  Changing the voltage divider resistor, ie the bias resistor, shifts the area of greatest sensitivity.

As Sach points out, the thermistor sensitivity can be calculated simply by plotting the first derivative of the curve (easily estimated using the finite difference method of calculating the instantaneous slope).  If you remember your calculus, the first derivative gives the instantaneous rate of change of a function, or slope. More simply, the greater the instantaneous rate of change (slope), the greater the temperature sensitivity. 

The next plot shows the thermistor sensitivity for various resistor values.  From this, it can be seen that greater resistor values shift the sensitivity out to higher temperature ranges, but at the trade-off of reduced peak resolution (which is not a concern for this project where greater resolution is not required).

<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/Maverick%20probes%20volt%20div%20sensitivity%20unoptimised.png?raw=true">

*Image: Unoptimised Thermistor Sensitivity vs Temp for Range of Bias Resistors*


#### Optimising the Thermistor Sensitivity for the CloudSmoker Project

The CloudSmoker project uses two temperature probes, each with a different function:

* MeatProbe - skewer type probe designed to be inserted into meat and measure the internal meat temperature
* PitProbe - blunt-nosed probe to measure the internal smoker temperature at grill level

Each probe targets a different temperature range; that is the MeatProbe targets a lower internal meat temperature range than the higher grill temperature measured by the PitProbe.  As such, I selected different resistor values for each probe to ensure they were optimised over the target temperature ranges for their function.  In the case of the MeatProbe, I wanted the greatest sensitivity to cover a range of final internal meat temperatures covering a variety of meat types.  For the PitProbe, the grill temperature range needs to cover a range from "low and slow" (107-121 deg C) to more traditional higher temperature indirect roasting methods (120-175 deg C)


The following plot shows the optimised sensitivity curves for each probe.  Standard 1% resistor values in values I had at hand were chosen:  

* MeatProbe:  9.09k ohms / 1%
* PitProbe:  75.0 k ohms / 1%


<img src="https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Images/Maverick%20probes%20volt%20div%20sensitivity%20optimised.png?raw=true">

*Image: Optimised Temperature Sensitivity following Bias Resistor Selection*




