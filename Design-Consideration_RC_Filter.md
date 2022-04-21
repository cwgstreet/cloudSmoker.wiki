### 3.3.4 Thermistor Input RC Filter

Looking at the [Heatermeter](https://github.com/CapnBry/HeaterMeter/issues/16) project, they reported much improved temperature measurement results and stability when they employed an RC filter in a project version update.

<img align="right" height="200" src="https://github.com/cwgstreet/cloudSmoker/blob/e302c4cffa8bb0895230cad69e6e75134fb9bc5d/Images/RC-filter.jpg">

An RC filter is a simple low-pass filter that removes high frequency noise.  In the case of the cloudSmoker project, the most likely source of high frequency noise would be mains hum (~50 Hz) picked up by the long temperature probe wires.  Given barbecue temperature change and measurements is a slow process, I felt safe trying to design a filter to remove anything above 15 Hz.  


<p align="center">
  <img  height="300" src="https://github.com/cwgstreet/cloudSmoker/blob/b8b07cd003dc2987a32aa4fef5a3850d6513e782/Images/RC-filter-cloudSmoker.jpg">
</p>

