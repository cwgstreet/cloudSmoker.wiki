### ESP32-C3-WROOM-02U-N4 Final Physical Pinout (cloudSmoker_ver2)

### ESP32-C3-WROOM-02U Pin Assignment (v2.1)

| IO | Signal Name | Component | Function | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **0** | `ADC_VBAT` | INA219 / Internal | Analog In | Monitor 5V rail/Battery via internal ADC1_CH0. |
| **1** | `ENC_SW` | KY-40 Switch | Digital In | Encoder push-button; YABL gesture support. |
| **2** | `I2C_SDA` | ADS1115 / INA | I2C Data | Pull-up to 3.3V; Connects to ADC & Power Monitor. |
| **3** | `I2C_SCL` | ADS1115 / INA | I2C Clock | Pull-up to 3.3V; Connects to ADC & Power Monitor. |
| **4** | `ENC_CLK` | KY-40 CLK | Digital In | Encoder Phase A; Interrupt driven. |
| **5** | `ENC_DT` | KY-40 DT | Digital In | Encoder Phase B; Interrupt driven. |
| **6** | `SPI_SCK` | GC9A01 | SPI Clock | Hardware SPI Clock (FSPICLK). |
| **7** | `SPI_MOSI` | GC9A01 | SPI MOSI | Hardware SPI Data (FSPID). |
| **8** | `DISP_DC` | GC9A01 | Data/Cmd | Strapping pin; must be HIGH at boot. |
| **9** | `DISP_RST` | GC9A01 | Reset | Strapping pin; must be HIGH at boot. |
| **10** | `DISP_CS` | GC9A01 | Chip Select | Dedicated SPI Chip Select. |
| **18** | `USB_D-` | USB-C | Native USB | ProTek SRV05 Protected. |
| **19** | `USB_D+` | USB-C | Native USB | ProTek SRV05 Protected. |
| **20** | `UART_RX` | Debug Port | Serial In | Hardware UART RX for programming/logs. |
| **21** | `UART_TX` | Debug Port | Serial Out | Hardware UART TX for programming/logs. |

Hardware Integration Details

    Thermistor Signal Chain:

        The four Maverick probes connect to the ADS1115 inputs (A0–A3).

        PR1, PR2, PR3, and PR4 are used as the reference resistors in your dividers. Given the 1MΩ high impedance of the GT-2 thermistors, ensure your PCB layout for these resistors is exceptionally clean to avoid leakage current.

        The 16Hz Low Pass Filter (100kΩ/0.1µF) should be placed immediately before the ADS1115 input pins.

    I2C Bus (GPIO 2 & 3):

        Both the ADS1115 and the INA219 (Power Monitoring) share this bus.

        Since the ADS1115 is often a 5V-tolerant device but the ESP32-C3 is 3.3V, your MOSFET Level Shifter should be placed here if you are powering the ADS1115 at 5V for better resolution.

    Display & Encoder:

        The GC9A01 uses the hardware SPI pins (6, 7, 10).

        The KY-40 is mapped to GPIO 4 and 5 for the rotation, and GPIO 1 for the switch, keeping them physically grouped on the header for easier wiring.

    USB Protection:

        The SRV05-4-P-T7 should be placed as close to the physical USB-C connector as possible, protecting the D+/D- lines (GPIO 18/19) and the 5V VBUS line.



---
| Mod Pin | Pin Name | Assignment | Purpose | Requirement / Constraint |
| :--- | :--- | :--- | :--- | :--- |
| **1** | 3V3 | **3.3V Power** | Main Power Input | 3.0V - 3.6V |
| **2** | EN | **Reset Button** | Hardware Reset | **HIGH** (Pull-up required) |
| **3** | IO4 | **[FREE / EXPANSION]** | Future Use (User Button?) | No boot constraints |
| **4** | IO5 | **I2C SDA** | **I2C Bus Block** | Pull-up required |
| **5** | IO6 | **I2C SCL** | **I2C Bus Block** | Pull-up required |
| **6** | IO7 | **Status LED** | System Heartbeat (Blink test) | General GPIO |
| **7** | IO8 | **[UNUSED]** | Internal Strapping | Defaults HIGH |
| **8** | IO9 | **Boot Button** | Bootloader Entry | **HIGH** for normal boot |
| **9** | GND | **Ground** | Common Ground | Reference |
| **10** | IO10 | **[UNUSED]** | Expansion GPIO | General GPIO |
| **11** | RXD | **Debug RX** | **UART Block** | Fixed UART Pin |
| **12** | TXD | **Debug TX** | **UART Block** | Fixed UART Pin |
| **13** | IO18 | **USB D-** | **USB Block** | Differential Pair |
| **14** | IO19 | **USB D+** | **USB Block** | Differential Pair |
| **15** | IO3 | **SPI MOSI** | **SPI Display Block**| General GPIO |
| **16** | IO2 | **SPI SCK** | **SPI Display Block**| **HIGH** (Strapping Pin) |
| **17** | IO1 | **SPI MISO** | **SPI Display Block**| General GPIO |
| **18** | IO0 | **SPI CS** | **SPI Display Block**| General GPIO |

### Routing Summary:
*   **Contiguous Blocks**: You have a 2-pin I2C block (4-5), a 4-pin Communication block (11-14), and a 4-pin SPI block (15-18).
*   **Expansion**: IO4 (Pin 3), IO8 (Pin 7), and IO10 (Pin 10) are your "safety" pins if you need to add more sensors or features later.

---
**********************************
---




### ESP32-C3-WROOM-02U-N4 Full Pinout & Recommendation Table


| Mod Pin | Pin Name | Recommended Connection | Function / Role | Strapping / Special |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 3V3 | **3.3V Power** | Main Power Input | - |
| 2 | EN | **Reset Button** | Chip Enable / Reset | **Must be HIGH** |
| 3 | IO4 | **I2C SDA** | I2C Data | - |
| 4 | IO5 | **I2C SCL** | I2C Clock | - |
| 5 | IO6 | **SPI MISO** | SPI Data In | - |
| 6 | IO7 | **SPI MOSI** | SPI Data Out | - |
| 7 | IO8 | **[UNUSED / FREE]** | General GPIO | Strapping Pin |
| 8 | IO9 | **Boot Button** | Boot Mode Select | **Must be HIGH** |
| 9 | GND | **Ground** | Common Ground | - |
| 10 | IO0 | **ADC Input** | Analog Input (ADC1) | - |
| 11 | IO1 | **[UNUSED / FREE]** | General GPIO | - |
| 12 | IO2 | **SPI SCK** | SPI Clock | **Must be HIGH** |
| 13 | IO3 | **Status LED** | LED Output | - |
| 14 | IO10 | **SPI CS** | SPI Chip Select | - |
| 15 | IO18 | **USB D-** | Native USB Data- | - |
| 16 | IO19 | **USB D+** | Native USB Data+ | - |
| 17 | TXD | **Debug TX** | UART0 Transmit | - |
| 18 | RXD | **Debug RX** | UART0 Receive | - |
| PAD | GND | **Ground** | Thermal / Shield GND | - |

### Design Summary

*   **Dedicated Boot/Reset**: Pins **2 (EN)** and **8 (IO9)** are set up for your tactile switches. This is the "standard" way to handle manual flashing and resets.
*   **Safe I2C/SPI**: I2C is on **IO4/IO5** and SPI is on **IO6/IO7/IO2/IO10**. These avoid any overlap with the Boot button or the USB controller.
*   **Analog & LED**: Your LED is safe on **IO3**, and your analog sensor is on **IO0** (ADC1), ensuring no interference with Wi-Fi operations.
*   **Remaining Expansion**: You have **GPIO 8** and **GPIO 1** still fully available for other sensors or triggers if your design grows.

---

### ESP32-C3-WROOM-02U-N4 Recommended Pin Mapping (V2)


| Mod Pin | Pin Name | Recommended Connection | Strapping / Special Role | State at Boot |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 3V3 | **3.3V Power Supply** | 3.0V ~ 3.6V Input | - |
| 2 | EN | **Reset Button (Tactile)** | Chip Enable (High=Run) | **HIGH** |
| 3 | IO4 | **I2C SDA** | General GPIO / ADC1_CH4 | - |
| 4 | IO5 | **I2C SCL** | General GPIO / ADC1_CH5 | - |
| 5 | IO6 | **SPI MISO** | General GPIO / FSPIMISO | - |
| 6 | IO7 | **SPI MOSI** | General GPIO / FSPIMOSI | - |
| 7 | IO8 | **Unused / Floating** | Strapping Pin | Don't Care |
| 8 | IO9 | **Boot Button (Tactile)** | **Strapping Pin (BOOT)** | **HIGH** |
| 9 | GND | **Ground** | Common Ground | - |
| 10 | IO0 | **ADC Input** | ADC1_CH0 | - |
| 11 | IO1 | **User Button / GPIO** | ADC1_CH1 | - |
| 12 | IO2 | **SPI SCK** | Strapping Pin | **HIGH** |
| 13 | IO3 | **Status LED (Blink)** | General GPIO / ADC1_CH3 | - |
| 14 | IO10 | **SPI CS** | FSPICS0 | - |
| 15 | IO18 | **USB D-** | USB-Serial-JTAG | - |
| 16 | IO19 | **USB D+** | USB-Serial-JTAG | - |
| 17 | TXD | **UART0 TX (Logging)** | Debug Serial TX | - |
| 18 | RXD | **UART0 RX (Debug)** | Debug Serial RX | - |

### Design Justification & Hardware Notes

*   **LED Isolation**: The **Status LED** is now on **GPIO 3**. This moves it away from **GPIO 8** (a strapping pin), preventing any potential current draw or voltage drop from interfering with the chip's internal boot-strapping logic.
*   **I2C Safety**: SDA/SCL are on **GPIO 4 & 5**. This avoids **GPIO 9**, preventing I2C bus traffic or the "Boot" button from causing unexpected bootloader entries or bus crashes.
*   **ADC Reliability**: **GPIO 0** (ADC1_CH0) is used for analog input. Being on **ADC1** ensures it works reliably even when **Wi-Fi** is actively transmitting.
*   **Bootloader Control**: **GPIO 9** is dedicated to the Boot tactile switch. Pulling this LOW during a Reset (EN toggle) triggers the internal ROM bootloader for firmware flashing.
*   **Native USB**: **GPIO 18 & 19** are connected directly to the USB D-/D+ lines. This eliminates the need for an external USB-to-UART bridge chip.
*   **Firmware Setup**: Remember to define your pins in your code:
    *   `Wire.setPins(4, 5);` for I2C.
    *   `pinMode(3, OUTPUT);` for your LED.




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
