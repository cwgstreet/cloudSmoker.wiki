# cloudSmoker_v2 Master Pinout 

| Pin # | Pin Name | Signal Name | Component | Logic Type | Hardware / Layout Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 3V3 | `+3.3V` | TLV767 LDO | Power | Main 3.3V rail entry; local decoupling. |
| 2 | EN | `RESET` | Reset Switch | Input | Keep away from SPI SCK to avoid noise-tripped resets. |
| 3 | IO04 | `DISP_DC` | Display | Output | Grouped with display signals on Left Side. |
| 4 | IO05 | `DISP_BL` | Display | PWM | **Noisy PWM** moved to Left side, away from ADC. |
| 5 | IO06 | `SPI_SCK` | Display | Output (HS) | **Primary Noise Source.** Isolated on Left bank. |
| 6 | IO07 | `SPI_MOSI` | Display | Output (HS) | High-speed data; paired with SCK on Left. |
| 7 | IO08 | `DISP_CS` | Display | Output | Strapping pin; active-low (High at boot) is safe. |
| 8 | IO09 | `BOOT` | Boot Switch | Strapping | Standard strapping; keep trace short to button. |
| 9 | GND | `GND` | Ground | Ground | Connection to internal GND plane via thermal vias. |
| 10 | IO10 | `ENC_SW` | Encoder | Input | Quiet signal; starts Right Side "Quiet Zone." |
| 11 | IO20 | `DEBUG_RX` | UART Header | Input | Comms zone (Top Right exit). |
| 12 | IO21 | `DEBUG_TX` | UART Header | Output | Comms zone (Top Right exit). |
| 13 | IO18 | `USB_D-` | USB-C | Diff Pair | 90 ohm differential pair; route to top edge. |
| 14 | IO19 | `USB_D+` | USB-C | Diff Pair | 90 ohm differential pair; route to top edge. |
| 15 | IO03 | `ENC_CLK` | Encoder | Input | **Quiet Shield:** Buffer between USB and I2C. |
| 16 | IO02 | `ENC_DT` | Encoder | Input | **Quiet Shield:** Bordering sensitive I2C pins. |
| 17 | IO01 | `I2C_SCL` | ADS1115 ADC | I2C | **Analog Sanctuary (Bottom Right).** |
| 18 | IO00 | `I2C_SDA` | ADS1115 ADC | I2C | **Analog Sanctuary (Bottom Right).** |

# 1. Functional Partitioning
The layout is divided into two distinct zones based on the physical pin mapping of the ESP32-C3 module to prevent digital switching noise from coupling into analog measurement traces.

### Left Side (Pins 1–8): The High-Speed "Noisy" Zone
* **SPI Isolation:** All high-frequency display signals (SCK, MOSI, DC) are consolidated here. By keeping these on the left side, the high-speed return currents are physically isolated from the ADC.
* **PWM Relocation:** The Display Backlight (PWM) is moved to Pin 4. This ensures that the sharp switching edges of the backlight dimming do not induce "ghost" voltage spikes in the thermistor bias circuit.

### Right Side (Pins 10–18): The "Analog Sanctuary" & Comms
* **The Sanctuary (Bottom Right):** Pins 17 and 18 (I2C) are placed at the furthest physical point from the SPI clock. This is the designated landing zone for the **ADS1115** and the **PR1, PR2, PR3, and PR4** precision bias resistors.
* **The Static Buffer (Center Right):** Pins 15 and 16 (Rotary Encoder) act as a "Quiet Shield." Because these pins are mechanically switched and electrically static during temperature sampling, they provide a physical barrier between the High-Speed USB data (Pins 13/14) and the I2C bus.


# 2. Placement Justification: JST-XH Thermistor Headers (Bottom-Right)

## 1. Minimal Loop Area & Signal Integrity
* **Trace Compression:** Placing the JST-XH headers in the bottom-right allows for the shortest possible traces between the board entry point, the **SRV05-4-P-17** ESD protection, and the **PR1–PR4** precision resistors.
*  **Noise Reduction:** Concentrating these components in the "Analog Sanctuary" minimizes the risk of high-impedance traces acting as antennas for digital noise from the USB-C or ESP32-C3 high-speed pins.

## 2. Mechanical Integration & Enclosure Wiring
*  **Proximity to Panel Jacks:** Placing headers in the bottom-right minimizes the internal wire harness length to the enclosure-mounted 2.5mm audio jacks. Shorter wiring reduces EMI pickup in the high-sensitivity 1MΩ circuit.
* **Serviceability:** Grouping off-board thermistor connections in one corner simplifies cable management, keeping analog wires away from UI display cables and power input.

## 3. Grounding and Shielding
* **Localized Analog Ground:** This placement supports a dedicated "quiet" analog ground pour. All thermistor returns and 1µF filter capacitors (**C5–C8**) can tie to this local plane before a single-point connection to system ground.
* **ESD Discharge Path:** The **SRV05-4-P-17** can be placed immediately adjacent to the JST-XH headers, shunting static discharge from probes to ground at the board edge before it reaches the **ADS1115**.

## 4. Signal Chain Landing Zone
1. **Corner Entry:** JST-XH Connectors.
2. **Protection:** SRV05-4-P-17 ESD Array.
3. **Bias Stage:** PR1, PR2, PR3, PR4 (120k 0.1% Precision Resistors).
4. **Filtering:** 16Hz RC Low-Pass Filters (R8, R9, R11, R12 & C5, C6, C7, C8).
5. **ADC Landing:** ADS1115 (AIN0-AIN3).

# Hardware Justification: Shared BOOT / DISP_RST (IO09)

## 1. GPIO Efficiency
* **Resource Preservation:** Using IO09 for both the physical Boot/Flash button and the Display Reset saves a precious GPIO for other functional tasks, such as the I2C bus or Rotary Encoder.

## 2. Power-On Sequence
* **Synchronous Start:** By tying the Display Reset to the system's Boot/Flash line, the GC9A01 is guaranteed a clean hardware reset whenever the system is prepared for a firmware flash or a manual restart.
* **Strapping Safety:** IO09 is naturally pulled HIGH for normal boot; this matches the GC9A01's requirement for a "High" state to remain active, preventing the display from being stuck in reset during normal power-up.

## 3. Implementation Note
* **External Pull-up:** Ensure a 10kΩ resistor is present on this net to keep the line stable and HIGH during boot, preventing floating states from entering the ROM Bootloader accidentally.

# Physical Layout & EMI Justification: cloudSmoker_ver2c


## 2. Layout & Routing Guidelines

### Precision Bias Circuit (PR1–PR4)
* **Trace Impedance:** With 1MΩ thermistors, even fingerprints or flux residue can cause leakage. Route the connections between the precision resistors (**PR1–PR4**) and the ADC with the shortest possible traces on the Top Layer.
* **Guard Ringing:** If board space allows, surround the traces from the thermistor JST connectors to the ADS1115 with a Ground Guard Ring to prevent surface leakage.

### High-Speed Differential Pairs (USB)
* **Route Geometry:** USB_D- (Pin 13) and USB_D+ (Pin 14) must be routed as a 90Ω differential pair. 
* **Exit Path:** These should exit the module and travel vertically toward the top edge of the PCB. This keeps the high-speed USB data bursts away from the sensitive bias voltage rails.

### Grounding and EMI
* **The Bridge:** Ensure a solid, unbroken Ground Plane (Layer 2) exists under the entire ESP32-C3 module. 
* **Stitching:** Use at least four thermal vias on the GND pad (Pin 9) to provide a low-impedance path for return currents, preventing them from wandering into the analog ground section.

## 3. Component Placement Map
* **Top Left:** Display Header, Reset/Boot Switches.
* **Top Right:** USB-C Connector (GT-USB-7010A5V), UART Debug Header.
* **Bottom Right:** ADS1115 ADC, PR1–PR4 Precision Resistors, and 16Hz Low-Pass Filter capacitors.
* **Right Edge:** JST-XH Thermistor Connectors.










---
old follows
---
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


