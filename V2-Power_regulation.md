# Power Regulation


### Power Budget


#### 3V3 Rail
|Component|Rail|Peak draw| Average draw|Comments|
|----|---|:----:|:----:|----|
|ESP32 C3 WROOM| 3V3| 400 mA| 100 mA| instantaneous peaks during WiFi transmission
|INA226| 3V3| -- | 33 uA| negligible
|EC11 Encoder|3V3|20mA|--| negligible (typically inactive)
|Indicator LEDs (2)| 3V3| -- | 35 uA| negligible
|**Total - 3V3 Rail**|**3V3**|420 mA|**100 mA**|| 

#### 5V Rail
|Component|Rail|Peak draw| Average draw|Comments|
|----|---|:----:|:----:|----|
|GC9A01 1.28" Display & Backlight|5V|50 mA|45 mA|Draws roughly 30 - 48 mA at max brightness
|ADS1115 ADC| 5V| --| 150 uA| |
|Thermistors| 5V| --| 20 uA| four voltage dividers draw a minuscule current (4 * 5V / 1x10^6 ohm)|
|BSS138 Level Shifters | 5V| 2mA| 0 mA| Static draw is effectively nil, peaking at less than 2 mA during active switching due to pull-up|
|Indicator LED (1)| 5V| -- | 17 uA| negligible
|**Total - 5V Rail**|**5v**|52 mA|**45 mA**|| 

#### Full board (combined rails) 
*  Total Worst-Case Peak System Current: **~385mA**
* Total Typical Operating Current: **~80 - 150 mA**
