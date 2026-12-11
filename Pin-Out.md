# cloudSmoker2 Pinouts

This page documents the pinouts and pinout logic for key components:
  * [ESP32-C3 Microcontroller](#esp32-c3-microcontroller)
  * [ADS1115 ADC](#ads1115-adc)
  * [INA226 Power Monitor](#ina226)
  * [Logic Level Shifters](#logic-level-shifters)
  * [TLV76733 3V3 LDO Voltage Regulator](#tlv76733-3v3-ldo-voltage-regulator)

---

## ESP32-C3 Microcontroller

One of the great features of modern Espressif ESP32 microcontrollers is the [**GPIO Matrix**](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/io_mux.html). This feature allows a user to map almost any digital peripheral function (such as UART, I2C, SPI, or PWM) to nearly any flexible GPIO pin in software.

I iterated back and forth with AI tools to optimise the ESP32 pinout from a **physical** on-board perspective, to make component placement and routing as good as possible. The goals were performance (in particular, keeping high-speed noise out of the analog measurements) and layout simplicity.

**Pinout for U4 (ESP32-C3-WROOM-02U-N4):**

| Pin # | Pin Name | Signal Name | Component | Logic Type | Hardware / Layout Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 3V3 | `+3.3V` | TLV76733 LDO | Power | Main 3.3V rail entry; local decoupling. |
| 2 | EN | `RESET` | Reset button (SW3) | Input | Keep away from SPI SCK to avoid noise-tripped resets. |
| 3 | IO04 | `DISP_DC` | Display | Output | 22 Ω series (R10). Grouped with display signals on the left side. |
| 4 | IO05 | `DISP_BL` | Display | PWM | **Noisy PWM** moved to the left side, away from the ADC. |
| 5 | IO06 | `SPI_SCK` | Display | Output (HS) | **Primary noise source.** 22 Ω series (R12). Isolated on the left bank. |
| 6 | IO07 | `SPI_MOSI` | Display | Output (HS) | High-speed data; 22 Ω series (R13). Paired with SCK on the left. |
| 7 | IO08 | `DISP_CS` | Display | Output | Strapping pin. 22 Ω series (R14). Chip select idles high. |
| 8 | IO09 | `BOOT_DISP_RST` | Boot button (SW2) and display reset | Strapping | Shared net. 22 Ω series (R15) and 10 kΩ pull-up (R16). Keep the trace short to the button. |
| 9 | GND | `GND` | Ground | Ground | Connection to internal GND plane via thermal vias. |
| 10 | IO10 | `ENC_SW` | Encoder | Input | Quiet signal; starts the right-side "quiet zone." |
| 11 | IO20 | `DEBUG_RX` | UART header | Input | Comms zone (top right exit). |
| 12 | IO21 | `DEBUG_TX/LED` | UART header and yellow debug LED (LED3) | Output | Comms zone (top right exit). Also drives the blink LED. |
| 13 | IO18 | `USB_D-` | USB-C | Diff pair | 90 Ω differential pair; route to top edge. |
| 14 | IO19 | `USB_D+` | USB-C | Diff pair | 90 Ω differential pair; route to top edge. |
| 15 | IO03 | `ENC_CLK` | Encoder | Input | **Quiet shield:** buffer between USB and I²C. |
| 16 | IO02 | `ENC_DT` | Encoder | Input | **Quiet shield:** borders the sensitive I²C pins. |
| 17 | IO01 | `I2C_SCL_3V3` | INA226 (direct) and ADS1115 (via level shifter) | I²C | **Analog sanctuary (bottom right).** |
| 18 | IO00 | `I2C_SDA_3V3` | INA226 (direct) and ADS1115 (via level shifter) | I²C | **Analog sanctuary (bottom right).** |

# 1. Functional Partitioning

Pinout design is intended to provide functional partitioning. The layout is divided into two zones, based on the physical pin mapping of the ESP32-C3 module, to stop digital switching noise coupling into the analog measurement traces.

### Left side (pins 1–8): higher-speed "noisy" zone

* **SPI isolation:** All high-frequency display signals (SCK, MOSI, DC) are grouped here. Keeping them on the left side isolates the high-speed return currents from the ADC.
* **PWM relocation:** The display backlight (PWM) is on pin 4. This keeps the sharp switching edges of the backlight dimming away from the thermistor bias circuit. For the display unit selected, the backlight is only a logic signal, which further reduces the noise risk.

### Right side (pins 10–18): the "analog sanctuary" and comms

* **The sanctuary (bottom right):** Pins 17 and 18 (I²C) are placed furthest from the SPI clock. They carry the bus to the INA226 directly and to the ADS1115 through the level shifters.
* **The static buffer (centre right):** Pins 15 and 16 (rotary encoder) act as a quiet shield. They're mechanically switched and electrically static during temperature sampling, so they form a physical barrier between the high-speed USB data (pins 13 and 14) and the I²C bus.

### 2. Placement justification: JST-XH thermistor headers (bottom)

#### 1. Minimal loop area and signal integrity
* **Trace compression:** Placing the JST-XH headers at the bottom gives the shortest possible traces from the board entry point, through the SRV05-4-P-T7 ESD protection, to the PR1 to PR4 precision bias resistors.
* **Noise reduction:** Concentrating these parts in the analog zone reduces the risk of high-impedance traces acting as antennas for digital noise from the USB-C or ESP32-C3 high-speed pins.

#### 2. Mechanical integration and enclosure wiring
* **Proximity to panel jacks:** Headers at the bottom minimise the internal harness length to the enclosure-mounted 2.5 mm audio jacks. Shorter wiring reduces EMI pickup in the high-sensitivity 1 MΩ circuit.
* **Serviceability:** Grouping the off-board thermistor connections on the bottom edge simplifies cable management, and keeps the analog wires away from the display cables and the power input.

#### 3. Grounding and shielding
* **Localised analog ground:** This placement supports a dedicated quiet analog ground pour. The thermistor returns and the 1 µF RC filter capacitors (C10 to C13) can tie to this local plane before a single-point connection to system ground.
* **ESD discharge path:** The SRV05-4-P-T7 sits immediately next to the JST-XH headers, shunting static discharge from the probes to ground at the board edge, before it reaches the ADS1115.

#### 4. Signal chain landing zone
1. **Corner entry:** JST-XH connectors.
2. **Protection:** SRV05-4-P-T7 ESD array.
3. **Bias stage:** PR1, PR2, PR3, PR4 (120 kΩ 0.1% precision resistors), fed from the +5 V rail.
4. **Filtering:** 16 Hz RC low-pass filters (R22 to R25 with C10 to C13).
5. **ADC landing:** ADS1115 (AIN0 to AIN3).

### Hardware justification: shared BOOT / DISP_RST (IO09)

As far as possible, strapping pins were not given dual use. This is the exception.

#### 1. GPIO efficiency
* **Resource preservation:** Using IO09 for both the Boot/Flash button and the display reset saves a GPIO for other functions, such as the I²C bus or the rotary encoder.

#### 2. Power-on sequence
* **Synchronous start:** Tying the display reset to the Boot/Flash line means the GC9A01 display gets a clean hardware reset whenever the system is prepared for a firmware flash or a manual restart.
* **Strapping safety:** IO09 is pulled high for normal boot. This matches the GC9A01's requirement for a high state to stay active, so the display isn't held in reset during normal power-up.

#### 3. Implementation note
* **External pull-up:** R16 (10 kΩ) keeps this net stable and high during boot, and prevents floating states from entering the ROM bootloader by accident.

> [!NOTE]
> **Component substitution: nine 10 kΩ resistors replaced with 9.1 kΩ**
> The nine 10 kΩ resistors (R11, R16, R17, R19, R21 to R25) were replaced with 9.1 kΩ (0603 package) because of factory inventory availability. These include the boot and reset pull-ups, the level-shifter pull-ups and the 16 Hz thermistor filters.
> * **Effect on the filters:** The thermistor filters move from 16 Hz to 17 Hz.
> * **Effect on the pull-ups:** They are slightly stronger, which gives a crisper transition to logic high and a little more protection against noise or floating pins.
> The schematic notes both effects as immaterial.

**Disclaimer:** _I used AI as a thought-partner to iterate on the flexible (matrix) ESP32 pinout, with priority on segmenting the board for signal integrity and ease of routing._

## ADS1115 ADC

| Pin # | Pin Name | Signal Name | Comment |
| :--- | :--- | :--- | :--- |
| 1 | ADDR | GND | Sets slave address 0x48. |
| 2 | ALERT/RDY | n/a | Not used; left unconnected per datasheet. |
| 3 | GND | GND | Ground. |
| 4 | AIN0 | PIT | Thermistor probe. |
| 5 | AIN1 | MEAT1 | Thermistor probe. |
| 6 | AIN2 | MEAT2 | Thermistor probe. |
| 7 | AIN3 | MEAT3 | Thermistor probe. |
| 8 | VDD | +5V | Higher resolution using the 5 V rail rather than 3V3. |
| 9 | SDA | I2C_SDA_5V | Via level shifter Q1. |
| 10 | SCL | I2C_SCL_5V | Via level shifter Q2. |

<br>

## INA226

| Pin # | Pin Name | Signal Name | Comment |
| :--- | :--- | :--- | :--- |
| 1 | A1 | GND | Slave address 0x40. |
| 2 | A0 | GND | Slave address 0x40. |
| 3 | ALERT | n/a | Unconnected, per datasheet. |
| 4 | SDA | I2C_SDA_3V3 | Direct; bypasses the level shifter. |
| 5 | SCL | I2C_SCL_3V3 | Direct; bypasses the level shifter. |
| 6 | VS | +3V3 | Runs from the 3V3 rail but measures the 5 V rail. |
| 7 | GND | GND | |
| 8 | VBUS | 5V LOAD | |
| 9 | VIN- | 5V LOAD | Kelvin connection to the load side of the shunt. |
| 10 | VIN+ | 5V SUPPLY | Kelvin connection to the supply side of the shunt. |

<br>

## Logic-level shifters

**Q1 BSS138**

| Pin # | Pin Name | Signal Name | Comment |
| :--- | :--- | :--- | :--- |
| 1 | Gate | +3V3 | |
| 2 | Source | I2C_SDA_3V3 | Pulled up to 3V3 by R18 (5.1 kΩ). |
| 3 | Drain | I2C_SDA_5V | Pulled up to 5V by R19 (10 kΩ). |

**Q2 BSS138**

| Pin # | Pin Name | Signal Name | Comment |
| :--- | :--- | :--- | :--- |
| 1 | Gate | +3V3 | |
| 2 | Source | I2C_SCL_3V3 | Pulled up to 3V3 by R20 (5.1 kΩ). |
| 3 | Drain | I2C_SCL_5V | Pulled up to 5V by R21 (10 kΩ). |

<br>

## TLV76733 3V3 LDO voltage regulator

| Pin # | Pin Name | Signal Name | Comment |
| :--- | :--- | :--- | :--- |
| 1 | OUT | +3V3 | Regulated 3V3 output. |
| 2 | SNS | +3V3 | |
| 3 | NC | n/a | Unconnected. |
| 4 | GND | GND | |
| 5 | EN | +5V | Tied to the 5 V input. |
| 6 | GND | GND | |
| 7 | NC | n/a | Unconnected. |
| 8 | IN | +5V | Input from the power bank via USB-C. |
| 9 | EP | GND | Exposed pad. |