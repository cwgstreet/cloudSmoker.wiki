# Breadboard

## Background
Although cloudSmoker1 is proof of concept, I threw together a quick breadboard facsimile of cloudSmoker2 so I could use it as test hardware for porting my code.  The breadboard implementation is not a 1:1 implementation of cloudSmoker2 as I just used the components that I had available at home but I did this in hope that I could get much of the firmware port work done, particularly the display, before the manufactured pcb arrives in the mail.

I don't have the exact parts available that are on my cloudSmoker2 board but I approximated the board by laying out a breadboard with:
* ESP32 Firebeetle V4 microcontroller (cloudSmoker2 uses ESP32 C3 WROOM 2U 4N)
* ADS1015 (cloudsmoker2 uses ADS1115)
* GC9A01 display - same one I will use for cloudSmoker2
* EC11 rotary encoder / switch module (same as I use for cloudSmoker2).
* 2 audio jacks for two channel thermistors (cloudSmoker2 expands this to four channels)
* breadboard is completely 3V3 while cloudSmoker2 has dual rails 3V3 (microcontroller) and 5V (display, ADC, thermistors); logic level shifters between ADC and ESP32.

## Breadboard pinout


| Component | Pin Function | FireBeetle V4 Pin | BB Location | BB Jumper Target |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | **VCC** (5V Supply) | **VCC** (5V Out) | Row 55, Col A | Row 55, Col B to E |
| **Display** | **RES** (Screen Reset) | **D4** (GPIO17) | Row 55, Col I | Row 55, Col F to H |
| **Display** | **3V3** (Backlight High) | **3V3** (3.3V Out) | Row 54, Col A | Row 54, Col B to E |
| **Display** | **BLK** (Backlight PWM) | **D5** (GPIO16) | Row 54, Col I | Row 54, Col F to H |
| **Display** | **GND** (Power Ground) | **GND** | Row 53, Col A | Row 53, Col B to E |
| **Display** | **CS** (Chip Select) | **D6** (GPIO13) | Row 53, Col I | Row 53, Col F to H |
| **Display** | **DC** (Data/Command) | **D7** (GPIO14) | Row 52, Col I | Row 52, Col F to H |
| **EC11 Knob** | **Pin A (S1)** (Encoder Phase) | **D8** (GPIO27) | Row 51, Col I | Row 51, Col F to H |
| **EC11 Knob** | **Pin B (S2)** (Encoder Phase) | **D9** (GPIO2) | Row 50, Col I | Row 50, Col F to H |
| **EC11 Knob** | **Push Button (Key)** (Switch) | **D10** (GPIO0)* | Row 49, Col I | Row 49, Col F to H |
| **I2C Sensor** | **I2C SCL** (Clock Line) | **D1** (GPIO22) | Row 45, Col I | Row 45, Col F to H |
| **I2C Sensor** | **I2C SDA** (Data Line) | **D0** (GPIO21) | Row 44, Col I | Row 44, Col F to H |
| **Display** | **SCL** (SPI Clock) | **D2** (GPIO18) | Row 43, Col A | Row 43, Col B to E |
| **Display** | **SDA** (SPI MOSI Data) | **D3** (GPIO23) | Row 42, Col A | Row 42, Col B to E |


