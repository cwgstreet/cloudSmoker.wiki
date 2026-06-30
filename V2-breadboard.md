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

| Component | Pin Function | FireBeetle Pin | Row (from VCC=56) | Side |
| :--- | :--- | :--- | :--- | :--- |
| **I2C Sensor** | **I2C SDA** | **IO21** | 49 | Right (F-J) |
| **I2C Sensor** | **I2C SCL** | **IO22** | 50 | Right (F-J) |
| **Display** | **SDA (MOSI)**| **IO23** | 47 | Right (F-J) |
| **Display** | **SCL (SCK)** | **IO18** | 46 | Right (F-J) |
| **Display** | **RES** | **D4 (IO27)** | 43 | Left (A-E) |
| **Display** | **BLK** | **D5 (IO9)** | 44 | Left (A-E) |
| **Display** | **CS** | **D6 (IO10)** | 45 | Left (A-E) |
| **Display** | **DC** | **D7 (IO13)** | 46 | Left (A-E) |
| **EC11 Knob** | **Pin A** | **D8 (IO5)** | 47 | Left (A-E) |
| **EC11 Knob** | **Pin B** | **D9 (IO2)** | 48 | Left (A-E) |
| **EC11 Knob** | **Switch** | **IO0** | 45 | Right (F-J) |


<div align="left">
  <img src="https://github.com/cwgstreet/cloudSmoker/blob/55eecd614ee032b21ecb826e092c222db0d60c78/Images/cloudSmoker2_breadboard_with_ESP32%20annotated.jpg?raw=true" width="100%" alt="breadboard">
</div>
<br>
