# cloudSmoker2 Pinouts

This page documents the pinouts and pinout logic for key components:
  * [ESP32-C3 Microcontroller](#esp32-c3-microcontroller)
  * [ADC1115 ADC](#adc1115-adc)
  * [INA226 Power Monitor](#ina226)
  * [Logic Level Shifters](#logic-level-shifters)
  * [TLV767 LDO Voltage Regulator](#tlv767-3v3-ldo-voltage-regulator)

---

## ESP32-C3 Microcontroller

One of the great features of modern Esperiff ESP32 microcontrollers is the [**GPIO Matrix**](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/io_mux.html).  This feature allows a User to map almost any digital peripheral function (such as UART, I2C, SPI, or PWM) to nearly any flexible GPIO pin in software.

I iterated back and forth with AI tools to optimise the ESP32 pinout from a **physical** on-board perspective to make actual component placement and routing as optimal as possible to achieve my goals of performance (in particular, avoid high speed noise leaking into analog measurements) and layout simplicity.

**Pinout for U4 (ESP32-C3-WROOM-02U-N4):**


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
Pinout design is intended to provide functional partioning; that is the layout is divided into two distinct zones based on the physical pin mapping of the ESP32-C3 module to prevent digital switching noise from coupling into analog measurement traces.

### Left Side (Pins 1–8):  Higher-Speed "Noisy" Zone
* **SPI Isolation:** All high-frequency display signals (SCK, MOSI, DC) are consolidated here. By keeping these on the left side, the high-speed return currents are physically isolated from the ADC.
* **PWM Relocation:** The Display Backlight (PWM) is moved to Pin 4. This ensures that the sharp switching edges of the backlight dimming do not induce "ghost" voltage spikes in the thermistor bias circuit.  Note that for the selected display unit, this is only a logic signal which further reduces noise risk. 

### Right Side (Pins 10–18): The "Analog Sanctuary" & Comms
* **The Sanctuary (Bottom Right):** Pins 17 and 18 (I2C) are placed at the furthest physical point from the SPI clock. This is the designated landing zone for the **ADS1115** and the **PR1, PR2, PR3, and PR4** precision bias resistors.
* **The Static Buffer (Center Right):** Pins 15 and 16 (Rotary Encoder) act as a "Quiet Shield." Because these pins are mechanically switched and electrically static during temperature sampling, they provide a physical barrier between the High-Speed USB data (Pins 13/14) and the I2C bus.


### 2. Placement Justification: JST-XH Thermistor Headers (Bottom)

#### 1. Minimal Loop Area & Signal Integrity
* **Trace Compression:** Placing the JST-XH headers in the bottom allows for the shortest possible traces between the board entry point, the **SRV05-4-P-17** ESD protection, and the **PR1–PR4** precision resistors.
*  **Noise Reduction:** Concentrating these components in the "Analog Sanctuary" minimizes the risk of high-impedance traces acting as antennas for digital noise from the USB-C or ESP32-C3 high-speed pins.

#### 2. Mechanical Integration & Enclosure Wiring
*  **Proximity to Panel Jacks:** Placing headers in the bottom minimizes the internal wire harness length to the enclosure-mounted 2.5mm audio jacks. Shorter wiring reduces EMI pickup in the high-sensitivity 1MΩ circuit.
* **Serviceability:** Grouping off-board thermistor connections on bottom edge simplifies cable management, keeping analog wires away from UI display cables and power input.

#### 3. Grounding and Shielding
* **Localized Analog Ground:** This placement supports a dedicated "quiet" analog ground pour. All thermistor returns and 1µF filter capacitors (**C5–C8**) can tie to this local plane before a single-point connection to system ground.
* **ESD Discharge Path:** The **SRV05-4-P-17** can be placed immediately adjacent to the JST-XH headers, shunting static discharge from probes to ground at the board edge before it reaches the **ADS1115**.

#### 4. Signal Chain Landing Zone
1. **Corner Entry:** JST-XH Connectors.
2. **Protection:** SRV05-4-P-17 ESD Array.
3. **Bias Stage:** PR1, PR2, PR3, PR4 (120k 0.1% Precision Resistors).
4. **Filtering:** 16Hz RC Low-Pass Filters (R8, R9, R11, R12 & C5, C6, C7, C8).
5. **ADC Landing:** ADS1115 (AIN0-AIN3).

### Hardware Justification: Shared BOOT / DISP_RST (IO09)

As much as possible, strapping pins were not given dual use; however, 

#### 1. GPIO Efficiency
* **Resource Preservation:** Using IO09 for both the physical Boot/Flash button and the Display Reset saves a precious GPIO for other functional tasks, such as the I2C bus or Rotary Encoder.

#### 2. Power-On Sequence
* **Synchronous Start:** By tying the Display Reset to the system's Boot/Flash line, the GC9A01 based display is guaranteed a clean hardware reset whenever the system is prepared for a firmware flash or a manual restart.
* **Strapping Safety:** IO09 is naturally pulled HIGH for normal boot; this matches the GC9A01's requirement for a "High" state to remain active, preventing the display from being stuck in reset during normal power-up.

#### 3. Implementation Note
* **External Pull-up:** Ensure a 10kΩ resistor is present on this net to keep the line stable and HIGH during boot, preventing floating states from entering the ROM Bootloader accidentally.

> [!NOTE]
> **Component Substitution: GPIO Pull-Up Resistor Strength**
> The standard pull-up resistors for the ESP32-C3 boot-strapping and I2C logic lines were modified from **10kΩ** design value to **9.1kΩ** actual (0603 package) due to factory inventory availability.
> * **Impact on Current:** Slightly lowers resistance, allowing marginally more current to flow to the 3.3V rail.
> * **Circuit Behavior:** This creates a slightly *stronger* pull-up effect and improves a crisp, rapid transition to a logic HIGH state while providing extra protection against electromagnetic noise or accidental floating pin states on critical lines.

**Disclaimer:**  _I used AI as a thought-partner to assist me with iterating the flexible (matrix) ESP32 pinout with priority placed on for segmenting the board for signal integrity and ease of routing._

## ADC1115 ADC

| Pin # | Pin Name | Signal Name | Comment|
| :--- | :--- | :--- | :--- |
|1 |ADDR | GND| Set slave address 0x48|
|2 | ALERT| n/a| not used - left floating per datasheet|
|3 | GND| GND| Power Pin|
|4 | AIN0|PIT | thermistor temp probe|
|5 | AIN1| MEAT1 | thermistor temp probe|
|6 |AIN2 |MEAT2 | thermistor temp probe|
|7 |AIN3 |MEAT3 | thermistor temp probe|
|8 | VDD|+5V Rail | higher resolution using 5V over 3V3 rail|
|9 | SDA|I2C_SDA_5V | to level shifter|
|10 | SCL|I2C_SCL_5V | to level shifter|

<br>

## INA226
| Pin # | Pin Name | Signal Name | Comment|
| :--- | :--- | :--- | :--- |
|1 | A1|GND | slave address 0x40|
|2 | A0| GND| slave address 0x40|
|3 |ALERT | n/a| floating per datasheet|
|4 |SDA |I2C_SDA_3V3 | bypass level shifter|
|5 | SCL| I2C_SCL_3V3| bypass level shifter|
|6 |VS |3V3 | can run on 3V3 rail but measure 5V rail|
|7 |GND |GND | |
|8 |VBUS | 5V LOAD| |
|9 | VIN-|5V LOAD | Kelvin connection to load side of shunt|
|10 |VIN+ | 5V SUPPLY| Kelvin connection to supply side of shunt|

<br>

## Logic-Level Shifters

**Q1 BSS138**
| Pin # | Pin Name | Signal Name | Comment|
| :--- | :--- | :--- | :--- |
|1 | Gate|+3V3 | |
|2 |Source |I2C_SDA_3V3 | pulled up to 3V3 by R18 (5.1 kΩ)|
|3 |Drain | I2C_SDA_5V | pulled up to 5V by R19 (10 kΩ)|


**Q2 BSS138**
| Pin # | Pin Name | Signal Name | Comment|
| :--- | :--- | :--- | :--- |
|1 | Gate|+3V3 | |
|2 |Source |I2C_SCL_3V3 | pulled up to 3V3 by R20 (5.1 kΩ)|
|3 |Drain | I2C_SCL_5V | pulled up to 5V by R21 (10 kΩ)|


<br>


## TLV767 3V3 LDO Voltage Regulator

| Pin # | Pin Name | Signal Name | Comment|
| :--- | :--- | :--- | :--- |
|1 | OUT|+3V3 | output regulated 3V3 rail|
|2 |SNS | +3V3 | |
|3 |NC | n/a| float - not used|
|4 |GND |GND | |
|5 |EN | +5V| |
|6 | GND|GND | |
|7 | NC | n/a| float - not used|
|8 | IN| +5V| Input +5V from power bank via USB-C|
|9 | EP| GND| |



