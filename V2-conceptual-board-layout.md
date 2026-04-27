## cloudSmoker_ver2 Conceptual Layout (Vertical Stack)

```text
       [ TOP EDGE: ANTENNA CLEARANCE ]
--------------------------------------------------

|                                                |
|       /|/|/|  [ESP32 ANTENNA]  |/|/|/          |
|                                                |
|           [ ESP32-C3-WROOM-02U ]               |
|                                                |
|  [I2C BUS]  <-- Pins 4/5       Pins 15-18 -->  |
|      |                                |        |
| [ADS1115 ADC]                  [DISPLAY HEADER]|
|      |                                |        |
| [ANALOG FILTERS]               [USER SWITCHES] |
|      |                                         |
| [2.5mm JACKS x4] (RIGHT EDGE)                  |
|                                                |
| ---------------- (SHIELDING ZONE) ------------ |
|                                                |
| [VOLTAGE REG]                  [USB DATA PAIR] |
|      |                                |        |
| [INA219 COULOMB]               [USB-C PORT]    |
|                                                |
--------------------------------------------------
      [ BOTTOM EDGE: POWER & DATA ENTRY ]
```

### Why this works for your Custom Case:
*   **Antenna on Top:** By putting the antenna at the top, you get the best line-of-sight for Wi-Fi.
*   **USB at Bottom:** Keeps the heavy USB cable from "tugging" the device off a table and keeps its noise far from the probes.
*   **Thermal Jacks on the Side:** If you put the jacks on the **Right Side**, they are physically closest to the ADC but far from the USB power entry.
*   **Display/Switch on Cover:** Your **SPI Pins (15-18)** are on the right side of the ESP32, perfectly positioned to run a short ribbon cable up to the case cover.

### Validation of Pin Assignments:
1.  **I2C (Left side of ESP32):** Drops straight down to the ADC and INA219.
2.  **SPI (Right side of ESP32):** Short path to the case cover for your display.
3.  **USB (Right side of ESP32):** These will have to cross "down" to the bottom port. Keep them on the opposite side of the board from the I2C lines to avoid interference.

How do you feel about the **Jacks being on the side** versus the top/bottom? It usually makes cable management easier on a desk or smoker shelf.
