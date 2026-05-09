# cloudSmoker_v2 Master Pinout 

### Final Physical Pinout - Module ESP32-C3-WROOM-02U-N4 


| Pin # | Pin Name | Signal Name | Component      | Logic Type | Hardware Notes                                              |
| :---  | :---     | :---        | :---           | :---       | :---                                                        |
| **1**  | 3V3      | `3V3`       | Power Rail     | Power      | Main MCU power. Decouple with 10uF + 100nF.                 |
| **2**  | EN       | $$\overline{RST}$$ | Reset Button   | Input      | System Reset. External 10k pull-up to 3.3V.                 |
| **3**  | GPIO4    | `ENC_CLK`   | KY-40 CLK      | Input      | Rotary Encoder Phase A.                                     |
| **4**  | GPIO5    | `ENC_DT`    | KY-40 DT       | Input      | Rotary Encoder Phase B.                                     |
| **5**  | GPIO6    | `SPI_SCK`   | GC9A01 SCK     | Output     | **High-Speed Zone:** Hardware SPI2 Clock.                  |
| **6**  | GPIO7    | `SPI_MOSI`  | GC9A01 MOSI    | Output     | **High-Speed Zone:** Hardware SPI2 Data.                   |
| **7**  | GPIO8    | `DISP_DC`   | GC9A01 DC      | Output     | **STRAP:** Must be HIGH. 10k pull-up to 3.3V.               |
| **8**  | GPIO9    | `nBOOT_RST` | GC9A01 RST     | I/O        | **STRAP:** Must be HIGH. 10k PU + 100nF cap + SW to GND.   |
| **9**  | GND      | `GND`       | Ground         | Power      | Main System Ground.                                         |
| **10** | GPIO10   | `DISP_CS`   | GC9A01 CS      | Output     | Hardware SPI2 Chip Select.                                  |
| **11** | GPIO20   | `RXD0`      | Rescue RX      | Input      | UART Receive. Connect to 4-pin Debug Header.                |
| **12** | GPIO21   | `TXD0 / LED`| Rescue TX / LED| Output     | UART Transmit. Includes 100R + Yellow LED to GND.           |
| **13** | GPIO18   | `USB_D-`    | USB-C Port     | Comms      | Native USB Data Minus (Internal USB/JTAG).                  |
| **14** | GPIO19   | `USB_D+`    | USB-C Port     | Comms      | Native USB Data Plus (Internal USB/JTAG).                   |
| **15** | GPIO3    | `I2C_SCL`   | I2C Bus        | Output     | **Sensitive:** 10k pull-up (ADS1115 / INA219).              |
| **16** | GPIO2    | `I2C_SDA`   | I2C Bus        | I/O        | **STRAP:** Must be HIGH. 10k pull-up serves as SDA pull-up. |
| **17** | GPIO1    | `ENC_SW`    | KY-40 SW       | Input      | Encoder push-button switch.                                 |
| **18** | GPIO0    | `DISP_BL`   | Backlight PWM  | Output     | Direct connection to Display BLK pin (Internal transistor). |

----

_Layout Notes_

 *   SPI Performance: SPI pin assignments (6, 7, and 10) use the dedicated hardware SPI on the ESP32 (software SPI is slower and risks a laggy display).  Note that MISO (GPIO 2) is omitted because the GC9A01 is a write-only display, freeing up a pin.

 *   **Quiet Side:** Pin 15 through 18 (GPIO 0, 1, 2, 3) handle noise sensitive I2C data from the ADS1115 and the battery monitor.  Keep these traces on the opposite side of the module from the high-speed 40MHz SPI Clock (Pin 5) to prevent signal induction.

 *   Strapping Pins (GPIO 8 & 9) are used for the Display's DC and RST lines. Since displays are typically driven HIGH by the MCU immediately after boot, they won't interfere with the ESP32-C3 entering its normal "SPI Boot" mode.

 *   Level Shifting Reminder: This designs powers the GC9A01 from the 5V rail to save current draw / thermal dissipation on the AMS1117 regulator.   Must ensure the display module you buy has an onboard 3.3V regulator so the 3.3V logic signals from the ESP32 are accepted correctly.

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


