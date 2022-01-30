# Appendix - Depreciated Design Work


*Note:  The decision to move to an external I2C ADS1015 ADC module with four analog pins (internally multiplexed) meant that I no longer was analog pin limited on the ESP8266*

## A2 - Multiplexer Switch
One issue with the ESP8266 is that it only has a single 10-bit ADC pin, yet my project design requires two or three analog temperature sensors as discussed in the previous section.  At first I thought this might force me back to the Arduino solution (which has multiple analog pins) when I stumbled across multiplexing as a solution.  Multiplexing allows me to combine multiple analog signals into a single signal.

There are a number of multiplexer chips available.  I ended up buying TI's CMOS 4066B Quad Bilateral Switch which can also be configured for mux / demux applications for up to four different analog signals [(datasheet info)](http://www.ti.com/product/CD4066B/description). The 4066B uses a digital control pin to "turn on/off" a switch across two analog input/output pins as shown in the diagram.  In retrospect, I'm not completely sure that this chip was the best choice for multiplexing.  On the positive side, switching between analog signals is easy by using software to instruct the ESP8266 to pull the respective 4066B control pin high to turn on the analog pin.  On the negative side, the lower the voltage, the higher the pin impedance becomes.  For my case using 3.3V, the datasheet indicates impedance could be as high as 250 ohms.  I'll investigate whether that causes me any issues but was encouraged after seeing online reports suggesting it works at 3.3V.  ***Alternatively, power at 5V (5V rail)?
***
<img src="http://thumbs4.picclick.com/d/l400/pict/261829114091_/100Pcs-Cd4066-Cd4066Be-Ti-Dip-14-Cmos-Quad-Bilateral.jpg" width="250"> <img src="http://www.learningaboutelectronics.com/images/4066-quad-bilateral-switch-pinout.png" width="200">


Note that the datasheet recommends not to float unused inputs, therefore all unused pins (particularly controlpins) 	need to be pulled low, in my case the unused control pin for switches C & D (pins 6 & 12).

#### Alternative Approach
An alternative approach is to bypass the ESP8266 ADC and the single analog input pin completely by using an external ADC such as the ADS1115, which is available as a low cost breakout board module, having

* 16 bit ADC
* 4 analogue channels or 2 differential channels
* I2C addressable

_Suppliers / More details:_

[Adafruit](https://www.adafruit.com/product/1085) | [Adafruit tutorial & datasheet](https://learn.adafruit.com/adafruit-4-channel-adc-breakouts?view=all)

[Aliexpress lower cost clone](https://www.aliexpress.com/item/4001167923292.html?spm=a2g0o.productlist.0.0.f20c706cJteTLz&algo_pvid=3c863694-55d8-49e5-97a9-f67632547226&algo_expid=3c863694-55d8-49e5-97a9-f67632547226-1&btsid=0b0a555316095566148714834e3688&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)