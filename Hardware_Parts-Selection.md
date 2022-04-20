### 2.1	Parts

The following table summarises the parts selected for this project.  Note prices were at the time of purchase and vary with supply/demand and exchange rate.
  
|Part| Function | Cost| Source| Datasheet
|----|------|-----:|------|------|
|ESP8266 ESP12F| Microprocessor / Wireless| A$ 2.10| [Aliexpress](https://www.aliexpress.com/item/1005002635141948.html?spm=a2g0o.9042311.0.0.27424c4dMjLRAl)|  [ESP-12F](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12f_product_specification_en.pdf) <br> [ESP-12K](https://docs.ai-thinker.com/_media/esp32/docs/esp-12k_规格书_en.pdf) |
|NodeMCU V1.0 (Rev2)| Microprocessor / Wireless; <br> Development board used for prototype based on ESP12E| A$12.95| [eBay](https://www.ebay.com.au/itm/NodeMCU-ESP8266-WiFi-V1-0-Rev-2-0-Dev-Board-Lua-Arduino-Raspberry-Pi-AU-STOCK/191571746317)|  [Summary](https://www.make-it.ca/nodemcu-details-specifications/) |
|AMS1117 Step down module| 5V to 3.3V conversion|A$ 0.67|[Ebay AU](http://www.ebay.com.au/itm/301980725005?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)|[KMS1117-3.3](http://www.chinakexin.com/pdf/AMS1117.pdf)|
|ADS1015 ADC module|External I2C 12-bit ADC |A$3.35|[Aliexpress](https://www.aliexpress.com/item/32596157253.html?spm=a2g0o.9042311.0.0.3c3e4c4dEjF3z9)|[datasheet](https://www.ti.com/lit/ds/symlink/ads1015.pdf)|
|Adafruit White Enclosure for Arduino| Project Box (note I now have a 3D printer and preferably would print enclosure)| A$ 22.56| [Core Electronics](http://core-electronics.com.au/white-enclosure-for-arduino-electronics-enclosure-1-0.html)| [CAD dimensions,](https://cdn-shop.adafruit.com/product-files/271/arduino_housing_01_160717.PDF) <br> [Tutorial](https://learn.adafruit.com/portable-solar-charging-tracker?view=all)
|LCD 1602 I2C display| Digital 2-line 16-character temperature display| A$ 1.50| [Ebay AU](http://www.ebay.com.au/itm/302095885649?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)|[Hitachi HD44780, ](http://lcd-linux.sourceforge.net/pdfdocs/hd44780.pdf)<br>[I2C PCF8574A backpack](https://arduinoinfo.mywikis.net/w/images/8/8e/Pcf8574a.pdf)
|Rotary Encoder Switch Module KY-40| Menu & character entry| A$ 0.76| [Aliexpress](https://www.aliexpress.com/item/The-32TA1600-logic-board-320WA01C-BF-C67271-In-stock-Best-price-and-good-service/599712551.html?spm=a2g0s.9042311.0.0.MmtRXJ)|[KY-040](https://www.handsontec.com/dataspecs/module/Rotary%20Encoder.pdf)
|Rotary Encoder knob| Turn knob| A$ 0.26| [Aliexpress](https://www.aliexpress.com/item/10Pcs-Volume-Control-Rotary-Knobs-Black-For-6mm-Dia-Knurled-Shaft-Potentiometer/32718318416.html?spm=a2g0s.9042311.0.0.MmtRXJ)|
|Maverick PR-001 Food Probe (fits ET-732/ET-733 Thermometer models)| Meat High Temp Probe w/ 6ft stainless steel braided cable| US$20.00| [Maverick Industries](https://www.maverickthermometers.com/product/pr-001/)|SeMitec thermistor [datasheet](https://github.com/cwgstreet/Cloud-Smoker-BBQ-Monitor/blob/master/Hardware/Maverick%20ET-732%20-%20733%20(Semitec%20105GT-2%20Thermistor)%20datasheet.pdf)
|Maverick PR-002 BBQ Probe| Smoker & Chamber (blunt) Temperature Probe w/ 6ft stainless steel braided cable| US$20.00| [Maverick Industries](https://www.maverickthermometers.com/product/pr-002/)|See above
| 2.5mm mono audio jack - panel mount| Enclosure temp probe receptacle jack (2 pieces)| A$ 1.90|[Jaycar](https://www.jaycar.com.au/2-5mm-socket-mono-switched/p/PS0105)|[Audio jack](https://www.cuidevices.com/product/resource/mj-2506.pdf)
|Miscellaneous passive electronic components|1) 75k + 9.1k ohm resistors (1%) for thermistor bias resistors<br>2) female Dupont wires to JST-XH connect LCD <br>3) 1x 470nF electrolytic capacitor for power stabilisation <br> 4) 2x 100k ohm resistors + 2x 100nF caps for RC lowpass thermistor filtering,<br>5) 2x 10k resistors I2C pull-up resistors| <A$ 5.00|[Jaycar](https://www.jaycar.com.au) or [EBAY AU](www.ebay.com.au), etc.|

_Note that if a manufacture's datasheet is not available for a specific part used in this project, then the linked datasheet is assumed to be an equivalent part_

<br>

**Depreciated Components (dropped from project)**

|Part| Function | Cost| Source| Datasheet
|----|------|-----:|------|------|
|ESP8266 ESP07| Microprocessor / Wireless| A$ 2.90| [Ebay AU](http://www.ebay.com.au/itm/351762667226?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)| [ESP-07](http://wiki.ai-thinker.com/_media/esp8266/docs/aithinker_esp_07_datasheet_en.pdf) <br> [ESP-07S](http://wiki.ai-thinker.com/_media/esp8266/a018ps01.pdf)|
|Ext Antenna 2.4 Ghz 3Dbi U-Fi (optional for use with ESP12K)|Improved Wifi connectivity|A$ 2.54| [Ebay AU](http://www.ebay.com.au/itm/301988843393?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)|
|ESP8266 Adaptor Plate| Easier connections - **considering dropping this** | A$ 1.00| [EBAY AU](http://www.ebay.com.au/itm/ESP8266-Serial-WIFI-Module-Adapter-Plate-For-ESP-07-ESP-08-ESP-12-WK-/272164913171?hash=item3f5e4b0013:g:u00AAOSwP~tW4i6e)|
TI CD4066BE| CMOS Quad bilateral switch used for analog multiplexing| A$ 0.27| [Ebay AU](http://www.ebay.com.au/itm/301924717351?_trksid=p2057872.m2749.l2649&ssPageName=STRK%3AMEBIDX%3AIT)| [CD4066B](https://www.ti.com/lit/ds/symlink/cd4066b.pdf?ts=1600863358090&ref_url=https%253A%252F%252Fwww.ti.com%252Fstore%252Fti%252Fen%252Fp%252Fproduct%252F%253Fp%253DCD4066BE)
| LM358 Dual OpAmp| Thermistor voltage scaling and offset for ADC specs (SOP8 SMD)| A$ 1.90|[Aliexpress](https://www.aliexpress.com/item/FREE-SHIPPING-50piece-LM358DR-SOP8-LM358-SOP-LM358DT-SMD-LM358DR2G-new/32773543339.html?spm=a2g0s.9042311.0.0.MmtRXJ)| [TI LM358](https://www.ti.com/lit/ds/symlink/lm158-n.pdf)






