### 3.3.4 Thermistor Input RC (Low-pass) Filter

<img align="right" height="150" src="https://github.com/cwgstreet/cloudSmoker/blob/e302c4cffa8bb0895230cad69e6e75134fb9bc5d/Images/RC-filter.jpg">

Looking at the [Heatermeter](https://github.com/CapnBry/HeaterMeter/issues/16) project, they reported much improved temperature measurement results and stability when they employed an RC filter in a project version update.


An RC filter is a simple low-pass filter that removes high frequency noise.  In the case of the cloudSmoker project, the most likely source of high frequency noise would be mains hum (~50 Hz) picked up by the long temperature probe wires.  Given barbecue temperature change and measurements is a slow process, I felt safe trying to design a filter to remove higher frequency noise above 10 Hz.  

[Okawa Electric Design](http://sim.okawa-denshi.jp/en/CRtool.php) has a pretty neat online filter RC design tool.  Using a 100k ohm resistor and a 0.1 uF capacitor resulted in the following low pass filter which had a cutoff frequency of ~16 Hz.  Perfect!  




<p align="center">
  <img  height="500" src="https://github.com/cwgstreet/cloudSmoker/blob/bcdc067ad9fc189658c129647923ead077a276bf/Images/RC-filter-ADC-cloudSmoker.jpg">
</p>

I used some polyester film capacitors and a couple of resistors that I had lying around and placed the RC filter components directly adjacent to the ADC input measurement pins.

