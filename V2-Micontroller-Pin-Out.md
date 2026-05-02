### ESP32-C3-WROOM-02U-N4 Final Physical Pinout (cloudSmoker_ver2)
### cloudSmoker v2.8 Master Pinout (The "Everything" Edition)

| Pin # | Pin Name | Signal Name | Component      | Logic Type | Hardware Notes                                              |
| :---  | :---     | :---        | :---           | :---       | :---                                                        |
| **1**  | 3V3      | `3V3`       | Power Rail     | Power      | Decouple with 10uF + 100nF.                                 |
| **2**  | EN       | `CHIP_EN`   | Reset Button   | Input      | External 10k pull-up to 3.3V.                               |
| **3**  | GPIO4    | `ENC_CLK`   | KY-40 CLK      | Input      | Encoder Phase A.                                            |
| **4**  | GPIO5    | `ENC_DT`    | KY-40 DT       | Input      | Encoder Phase B.                                            |
| **5**  | GPIO6    | `SPI_SCK`   | GC9A01 SCK     | Output     | **High-Speed Zone:** Hardware SPI2 Clock.                  |
| **6**  | GPIO7    | `SPI_MOSI`  | GC9A01 MOSI    | Output     | **High-Speed Zone:** Hardware SPI2 Data.                   |
| **7**  | GPIO8    | `DISP_DC`   | GC9A01 DC      | Output     | **STRAP:** 10k pull-up to 3.3V.                             |
| **8**  | GPIO9    | `DISP_RST`  | GC9A01 RST     | I/O        | **STRAP:** 10k pull-up + 100nF cap + SW to GND (nBOOT).     |
| **9**  | GND      | `GND`       | Ground         | Ground     | System ground.                                              |
| **10** | GPIO10   | `DISP_CS`   | GC9A01 CS      | Output     | Hardware SPI2 Chip Select.                                  |
| **11** | GPIO20   | `RXD0`      | Rescue RX      | Input      | Connect to 4-pin Rescue Header.                             |
| **12** | GPIO21   | `TXD0/LED`  | Rescue TX/LED  | Output     | **User LED here.** 100R resistor + Yellow LED to GND.        |
| **13** | GPIO18   | `USB_D-`    | USB-C Port     | Comms      | Native USB Data Minus.                                      |
| **14** | GPIO19   | `USB_D+`    | USB-C Port     | Comms      | Native USB Data Plus.                                       |
| **15** | GPIO3    | `I2C_SCL`   | I2C Bus        | Output     | **Sensitive:** 10k pull-up to 3.3V (ADS/INA).               |
| **16** | GPIO2    | `I2C_SDA`   | I2C Bus        | I/O        | **STRAP:** 10k pull-up (I2C SDA pull-up).                   |
| **17** | GPIO1    | `ENC_SW`    | KY-40 SW       | Input      | Encoder push-button.                                        |
| **18** | GPIO0    | `DISP_BL`   | Backlight PWM  | Output     | **Drive N-MOSFET Gate** to control 5V Backlight GND.        |
| **19** | GND      | `GND`       | Thermal Pad    | Ground     | Solder for heat dissipation.                                |

---

| Pin # | Pin Name | Signal Name | Component    | Logic Type | Layout & Hardware Notes                                     |
| :---  | :---     | :---        | :---         | :---       | :---                                                        |
| **1**  | 3V3      | `3V3`       | Power Rail   | Power      | Decouple with 10uF + 100nF near pin.                        |
| **2**  | EN       | `CHIP_EN`   | Reset Button | Input      | External 10k pull-up to 3.3V.                                |
| **3**  | GPIO4    | `ENC_CLK`   | KY-40 CLK    | Input      | Rotary Encoder Phase A.                                     |
| **4**  | GPIO5    | `ENC_DT`    | KY-40 DT     | Input      | Rotary Encoder Phase B.                                     |
| **5**  | GPIO6    | `SPI_SCK`   | GC9A01 SCK   | Output     | **High-Speed Zone:** Hardware SPI2 Clock.                   |
| **6**  | GPIO7    | `SPI_MOSI`  | GC9A01 MOSI  | Output     | **High-Speed Zone:** Hardware SPI2 Data.                    |
| **7**  | GPIO8    | `DISP_DC`   | GC9A01 DC    | Output     | **STRAP: Must be HIGH.** External 10k pull-up required.     |
| **8**  | GPIO9    | `DISP_RST`  | GC9A01 / BTN | I/O        | **STRAP: Must be HIGH.** 10k pull-up + 100nF cap + SW to GND.|
| **9**  | GND      | `GND`       | Ground       | Ground     | Main system ground.                                         |
| **10** | GPIO10   | `DISP_CS`   | GC9A01 CS    | Output     | Hardware SPI2 Chip Select.                                  |
| **11** | GPIO20   | `RXD0`      | Rescue UART  | Input      | **No external components.** Connect to 4-pin Debug Header.  |
| **12** | GPIO21   | `TXD0`      | Rescue UART  | Output     | **No external components.** Connect to 4-pin Debug Header.  |
| **13** | GPIO18   | `USB_D-`    | USB-C Port   | Comms      | Native USB Data Minus.                                      |
| **14** | GPIO19   | `USB_D+`    | USB-C Port   | Comms      | Native USB Data Plus.                                       |
| **15** | GPIO3    | `I2C_SCL`   | I2C Bus      | Output     | **Sensitive Zone:** 10k pull-up to 3.3V.                    |
| **16** | GPIO2    | `I2C_SDA`   | I2C Bus      | I/O        | **STRAP: Must be HIGH.** 10k pull-up (serves as I2C pull-up).|
| **17** | GPIO1    | `ENC_SW`    | KY-40 SW     | Input      | Encoder push-button.                                        |
| **18** | GPIO0    | `USER_LED`  | Yellow LED   | Output     | 100 ohm resistor in series to LED Anode.                    |
| **19** | GND      | `GND`       | Thermal Pad  | Ground     | Solder to center ground pad for thermal dissipation.        |

----

**OLD**

| Pin # | Pin Name | Signal Name | Component | Noise Zone | Strapping / Pull-up Req |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | 3V3 | `3V3` | Power Rail | Power | Add 10uF + 100nF decoupling caps. |
| **2** | EN | `CHIP_EN` | Reset/EN | Control | Pull-up to 3.3V via 10k resistor. |
| **3** | GPIO4 | `ENC_CLK` | KY-40 CLK | Input | Interrupt phase A. |
| **4** | GPIO5 | `ENC_DT` | KY-40 DT | Input | Interrupt phase B. |
| **5** | GPIO6 | `SPI_SCK` | GC9A01 | **Noisy (HS)** | Hardware SPI2 Clock (FSPICLK). |
| **6** | GPIO7 | `SPI_MOSI` | GC9A01 | **Noisy (HS)** | Hardware SPI2 MOSI (FSPID). |
| **7** | GPIO8 | `DISP_DC` | GC9A01 | Digital Out | **STRAP: Must be HIGH.** Add 10k pull-up. |
| **8** | GPIO9 | `DISP_RST` | GC9A01 | Digital Out | **STRAP: Must be HIGH.** Add 10k pull-up. |
| **9** | GND | `GND` | Ground | Ground | Unbroken solid ground plane. |
| **10** | GPIO10 | `DISP_CS` | GC9A01 | Digital Out | Dedicated Hardware SPI CS. |
| **11** | RXD0 | `UART_RX` | Debug Port | Digital Comms | GPIO20 (Serial Input). |
| **12** | TXD0 | `UART_TX` | Debug Port | Digital Comms | GPIO21 (Serial Output). |
| **13** | GPIO18 | `USB_D-` | USB-C Port | Digital Comms | Native USB D-; SRV05 protected. |
| **14** | GPIO19 | `USB_D+` | USB-C Port | Digital Comms | Native USB D+; SRV05 protected. |
| **15** | GPIO3 | `I2C_SCL` | I2C Bus | **Sensitive** | I2C Clock (ADS1115/INA); 10k pull-up. |
| **16** | GPIO2 | `I2C_SDA` | I2C Bus | **Sensitive** | **STRAP: Must be HIGH.** I2C 10k pull-up. |
| **17** | GPIO1 | `ENC_SW` | KY-40 Switch | Input | Switch button; YABL gesture support. |
| **18** | GPIO0 | `DISP_BL` | Backlight | PWM (Opt) | **Optional:** Display Backlight Control. |
| **19** | GND | `GND` | Ground | Ground | Thermal pad / Main module ground. |

### ESP32-C3-WROOM-02U Pin Assignment (v2.2)

---

Strategic Layout Notes for v2.2:

 *   SPI Performance: By using 6, 7, and 10, you are using the dedicated hardware silicon. This is the difference between a "laggy" menu and a professional-feeling interface. Note that we omit MISO (GPIO 2) because the GC9A01 is a write-only display, which frees up GPIO 2 for your I2C bus.

 *   Routing the "Quiet Side": Notice that Pin 15 through 18 (GPIO 0, 1, 2, 3) handle your sensitive I2C data from the ADS1115 and the battery monitor. Keep these traces on the opposite side of the module from the high-speed 40MHz SPI Clock (Pin 5) to prevent signal induction.

 *   Strapping Pins (GPIO 8 & 9): These are used for the Display's DC and RST lines. Since displays are typically driven HIGH by the MCU immediately after boot, they won't interfere with the ESP32-C3 entering its normal "SPI Boot" mode.

 *   Level Shifting Reminder: Since you are powering the GC9A01 from the 5V rail to save the AMS1117 regulator, just ensure the display module you buy has that onboard 3.3V regulator so the 3.3V logic signals from the ESP32 are accepted correctly.
---

Hardware Configuration & Routing Strategy
1. The High-Impedance Analog Chain

    ADS1115 & Precision Resistors: The four Maverick probes feed the ADS1115 (Channels A0–A3).

    PR1, PR2, PR3, and PR4 are the high-side bias resistors for the dividers. Since the GT-2 thermistors are 1MΩ, these PR resistors should be matched high-stability types to ensure accuracy.

    Filtering: The 16Hz Low Pass Filter (100kΩ/0.1µF) is critical. Place these as close to the ADS1115 input pins as possible to strip out 50/60Hz noise before the signal is digitized.

2. Logic Level Shifting

    If you are running the ADS1115 at 5V to maximize the dynamic range of the 1MΩ thermistors, the MOSFET level shifter must sit on the I2C lines (GPIO 2 & 3) to protect the ESP32-C3’s 3.3V logic.

3. Power & Protection

    INA219: Monitors the 5V input from the Nitecore NB1000. It shares the I2C bus with the ADS1115.

    SRV05-4-P-T7: Must be placed immediately behind the USB-C connector to clamp transients on the D+/D- lines and the 5V VBUS before they reach the ESP32 or the AMS1117 regulator.

4. UI Interaction

    KY-40: Mapped to GPIO 1, 4, and 5. This grouping keeps your low-speed user input signals physically clustered on the PCB, away from the high-speed 40MHz SPI clock (GPIO 6) used by the circular display.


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
