## Pin Mapping:  ESP32-C3-WROOM-02U-N4  


| Mod Pin | Pin Name | Recommended Connection | Strapping / Special Role | State at Boot |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 3V3 | **3.3V Power Supply** | 3.0V ~ 3.6V Input | - |
| 2 | EN | **Reset Button (Tactile)** | Chip Enable (High=Run) | **HIGH** |
| 3 | IO4 | **I2C SDA** | General GPIO / ADC1_CH4 | - |
| 4 | IO5 | **I2C SCL** | General GPIO / ADC1_CH5 | - |
| 5 | IO6 | **SPI MISO** | General GPIO / FSPIMISO | - |
| 6 | IO7 | **SPI MOSI** | General GPIO / FSPIMOSI | - |
| 7 | IO8 | **Status LED** | Strapping Pin | Don't Care |
| 8 | IO9 | **Boot Button (Tactile)** | **Strapping Pin (BOOT)** | **HIGH** |
| 9 | GND | **Ground** | Common Ground | - |
| 10 | IO0 | **ADC Input** | ADC1_CH0 | - |
| 11 | IO1 | **User Button / GPIO** | ADC1_CH1 | - |
| 12 | IO2 | **SPI SCK** | Strapping Pin | **HIGH** |
| 13 | IO3 | **Spare GPIO** | ADC1_CH3 | - |
| 14 | IO10 | **SPI CS** | FSPICS0 | - |
| 15 | IO18 | **USB D-** | USB-Serial-JTAG | - |
| 16 | IO19 | **USB D+** | USB-Serial-JTAG | - |
| 17 | TXD | **UART0 TX (Logging)** | Debug Serial TX | - |
| 18 | RXD | **UART0 RX (Debug)** | Debug Serial RX | - |

### Design Justification & Hardware Notes

*   **I2C Safety**: SDA/SCL are moved to **GPIO 4 & 5**. This avoids **GPIO 9**, which is a critical strapping pin. Separating them prevents your I2C bus traffic from accidentally triggering boot modes or crashing when the "Boot" button is pressed.
     *   **Library I2C pin Definition**: Some libraries default to GIO8/GPI09 for SDA/SCL.  Make sure to initialize the I2C bus to the correct pins using `Wire.setPins(4, 5);` before calling `Wire.begin();`.

*   **ADC Reliability**: **GPIO 0** is part of **ADC1**. Unlike ADC2, ADC1 pins can be used simultaneously with **Wi-Fi** without interference or software limitations.
*   **Bootloader Control**: **GPIO 9** is dedicated to your Boot button. Pressing this while toggling **EN (Reset)** will force the chip into Serial Download mode for firmware recovery.
*   **Built-in USB**: **GPIO 18 & 19** route directly to your USB connector. This allows for native programming and JTAG debugging without needing an external CP2102 or CH340 chip.
*   **Strapping Constraints**: **GPIO 2** must be HIGH at boot. Using it for **SPI SCK** is safe as SPI devices typically have high-impedance inputs that won't pull the pin LOW during the boot sequence.
