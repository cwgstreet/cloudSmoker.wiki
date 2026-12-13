# Parts List

cloudSmoker2 (Ver2f) was designed for JLCPCB fabrication and assembly. Component selection was driven by JLCPCB part availability and by keeping assembly costs down. Where practical, JLCPCB _Basic_ parts were chosen over _Extended_ parts, which carry an assembly surcharge. Where a _preferred extended_ part gives the same performance, it was used in preference to a standard extended part, since JLCPCB waives its extra fee.

Datasheets are available from JLCPCB by searching the JLCPCB or LCSC part number, or by searching the component name. Many are in Chinese.

---

## PCB assembly BOM (JLCPCB)

JLCPCB supplies and assembles these components. The designators match the schematic and `bom.csv`.

| Function | Component | Part number | JLCPCB part no. | Qty | Designators |
|:--- |:--- |:--- |:--- |:---:|:--- |
| Microcontroller | ESP32-C3 Wi-Fi and BLE module | ESP32-C3-WROOM-02U-N4 | C2926676 | 1 | U4 |
| External ADC | 16-bit ADC | ADS1115IRUGR | C2651328 | 1 | U6 |
| Power monitor | INA226 current and voltage monitor | INA226AIDGSR | C49851 | 1 | U2 |
| 3.3 V regulator | Low-noise LDO | TLV76733DGNR | C2873382 | 1 | U1 |
| USB-C connector | USB-C receptacle | GT-USB-7010ASV | C2988369 | 1 | U3 |
| ESD protection | USB and I/O ESD array | SRV05-4-P-T7 | C85364 | 2 | U5, U7 |
| I²C level shifter | N-MOSFET | BSS138 | C7420339 | 2 | Q1, Q2 |
| Thermistor bias | 120 kΩ 0.1% precision resistor | PTFR0603B120KP9 | C351687 | 4 | PR1 to PR4 |
| Current shunt | 100 mΩ shunt resistor | RLP25FEER100 | C160587 | 1 | R8 |
| USB-C CC pull-downs and level-shifter pull-ups | 5.1 kΩ | 0603WAF5101T5E | C23186 | 4 | R5, R7, R18, R20 |
| Red power LED current limit | 2.2 kΩ | 0603WAF2201T5E | C4190 | 1 | R1 |
| White power LED current limit | 1 kΩ | 0603WAF1001T5E | C21190 | 1 | R2 |
| Yellow LED current limit | 100 Ω | 0603WAF1000T5E | C22775 | 1 | R9 |
| Pull-ups and RC filter | 10 kΩ | 0603WAF1002T5E | C25804 | 9 | R11, R16, R17, R19, R21 to R25 |
| Signal series protection | 22 Ω | 0603WAF220JT5E | C23345 | 5 | R10, R12 to R15 |
| INA226 input filter | 10 Ω | 0603WAF100JT5E | C22859 | 2 | R4, R6 |
| Configuration link | 0 Ω jumper | 0603WAF0000T5E | C21189 | 1 | R3 |
| Decoupling | 100 nF | CC0603KRX7R9BB104 | C14663 | 3 | C3, C6, C7 |
| USB VBUS pi filter | 470 nF | CC0603KRX7R9BB474 | C1623 | 2 | C4, C5 |
| Decoupling | 1 µF | CL10A105KB8NNNC | C15849 | 6 | C1, C9 to C13 |
| Regulator output | 2.2 µF | CL10A225KO8NNNC | C23630 | 1 | C2 |
| ESP32 supply | 10 µF | CL21A106KAYNNNE | C15850 | 1 | C8 |
| Boot and reset | Tactile pushbutton | TS-1187A-B-A-B | C318884 | 2 | SW2, SW3 |
| Power LEDs and debug LED | Red, white and yellow 0603 LEDs | KT-0603R, 0603 white, FC-1608YXK-585F08 | C2286, C2290, C89811 | 1 each | LED1, LED2, LED3 |

**Note on the 10 kΩ resistors.** The design value is 10 kΩ. The board as assembled used 9.1 kΩ for these nine positions, because 10 kΩ stock ran out. The schematic notes this as immaterial: the RC filter moves from 16 Hz to 17 Hz, and the pull-ups are slightly stronger. If you order your own parts, use 10 kΩ.

**Solder jumpers.** JP1 and JP2 are copper solder bridges on the board, one for each power LED. Cut a bridge to disconnect its LED and save power.

---

## Builder-supplied parts

JLCPCB doesn't supply these, so source them separately.

| Component | Notes | Source |
|:--- |:--- |:--- |
| Temperature probes | Maverick ET-732 or ET-733 compatible. The thermistor must be 1 MΩ (1E06) NTC with β(25/85) = 4608 K. See [Compatible probes](#compatible-probes). | [Kitchen Supply USA](https://kitchensupply.com/products/maverick-replacement-probes?srsltid=AY6E960INwnhdyqif7BbmyhLjBTvzzFyER3D5xigCUoob6ied73zTvq0) [EBay](https://www.ebay.com.au/itm/292266222202)|
| Probe input jacks | Same Sky MJ1-2502, 2.5 mm switched panel jack, three terminals. See [Assembly](Assembly#7-prepare-probe-jacks). | [Digikey](https://www.digikey.com.au/en/products/detail/same-sky-formerly-cui-devices/MJ1-2502/2071259) |
| External Wi-Fi antenna | Linx ANT-2.4-LCW-RPS, RP-SMA, 2.4 GHz, 2 dBi minimum. | [Digikey](https://www.digikey.com.au/en/products/detail/te-connectivity-linx/ANT-2-4-LCW-RPS/9607800) |
| Antenna cable | U.FL to RP-SMA, 150 mm. SparkFun 18569. | [Digikey](https://www.digikey.com.au/en/products/detail/sparkfun-electronics/18569/15652895) |
| Display | GC9A01 1.28 in round TFT, 240 × 240 px, 65K or 262K colours, 4-wire SPI. Must be 3.3 to 5 V compatible. **Most Chinese clones are 3.3 V only, so check the listing carefully.**  You want one that clearly states 3.3-5V compatible and has eight pins including a Bkl (backlight) pin | [AliExpress](https://www.aliexpress.com/item/1005012154828592.html?spm=a2g0o.order_list.order_list_main.10.37331802Rh8I5G) |
| Rotary encoder | EC11-based module. | [AliExpress](https://tinyurl.com/3965aabu) |
| JST-XH connectors | Six female headers, 2.50 mm pitch, soldered to the board. See [Assembly](Assembly#5-solder-jst-xh-headers-onto-pcb). Also housings and crimp contacts for the probe and encoder wiring. | |
| DuPont housings and contacts | Five-position and four-position female housings and crimp contacts, for the encoder and display wiring. | |
| Probe wire | 24 AWG silicone-coated, flexible, 40 strands, 1.7 mm OD. | [Amazon](https://www.amazon.com.au/dp/B01LY9OC10?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) |
| Display gasket | Silicone tubing, 1 mm OD, 0.5 mm ID. | |
| Heat-set inserts | Eight M3 brass inserts, 5 mm OD × 4 mm long. | |
| Screws | Four M3 × 4 mm (PCB), two M3 × 4 mm (display clip), two M3 × 10 mm ultra-thin wafer-head (lid). | |
| Magnets | Ten 12 × 2 mm neodymium. | |
| Enclosure | Custom 3D-printed PETG enclosure. See [3D Printing](3D-Printing). | |
| Power source | USB power bank, 10,000 mAh recommended. See [Power Bank](Running-a-Cook#power-bank). A USB power supply also works. | |
| USB cable | USB-A to USB-C or USB-C to USB-C. | |
| Carrying case | EVA padded case, 27 × 12 × 7 cm. | [AliExpress](https://www.aliexpress.com/item/1005011785095302.html?spm=a2g0o.order_list.order_list_main.5.420618026lipPj) |

Optional printed parts: probe zip-tie labels, probe plug stops and probe spools. See [Assembly](Assembly#probes).

---

## Compatible probes
:warning: 
cloudSmoker2 is designed for Maverick ET-732 and ET-733 probes, which use the 1 MΩ, β(25/85) = 4608 K Semitec 105GT-2 thermistor. Maverick-brand probes now belong to [Kitchen Supply USA](https://kitchensupply.com/products/maverick-replacement-probes?srsltid=AY6E960INwnhdyqif7BbmyhLjBTvzzFyER3D5xigCUoob6ied73zTvq0). These models are compatible:

| Probe model | Description | Tested |
|:--- |:--- |:---:|
| PR-01 | 6 ft food probe | Yes |
| PR-002 | 6 ft BBQ (pit) probe | Yes |
| PR-022 | 6 ft waterproof hybrid probe | |
| PR-025 | 6 ft waterproof hybrid probe with handle | |
| PR-026 | 3 ft food probe | |
| PR-028 | 3 ft smoker probe | |

**Do not substitute a lower-impedance thermistor**, such as a 100 kΩ or 10 kΩ probe. The bias resistors and firmware assume the 1 MΩ thermistor. A different probe may need new bias resistors and firmware changes.

**Possible substitute.** [Stanbroil replacement meat probes, part Z020-72-SR](https://www.amazon.com/Stanbroil-Temperature-Thermometer-Replacement-IVA-WLTHERM/dp/B07RFVDCH8/ref=sr_1_1?dib=eyJ2IjoiMSJ9.ffDlYKP8GbSsrmYjfMhrB4_dGxsKhX07UFusi6icg1YSdBQhCuUa2f0JvEwBkDPfjqPPUIimhBX14Mi4gN4OqQ.F1-G4QpcUxYototltTpqkLDab3AlZ3E0ZWsZahk8tjk&dib_tag=se&keywords=maverick%2Bet-732%2Breplacement%2Bprobes&qid=1785721500&sr=8-1&th=1). Sold on Amazon USA not Amazon AU.  I haven't tested it with cloudSmoker2, and I couldn't obtain a datasheet. Stanbroil customer support confirmed R25 = 1 MΩ and β(25/85) = 4608 K, which should make it a drop-in replacement for the Maverick ET-732 and ET-733. If you use it, run the [calibration](Calibrating-Probes) before you cook.

---

## Major functional blocks

### ESP32-C3 microcontroller

The ESP32-C3-WROOM-02U module provides:

* Wi-Fi and Bluetooth LE
* Application processing
* A Wi-Fi setup portal
* I²C to the ADC, power monitor and level shifter, SPI to the display, and a UART header for debugging

### Thermistor measurement

* ADS1115 16-bit ADC
* Four 0.1% 120 kΩ bias resistors
* RC low-pass filter at 16 Hz
* High-impedance probe inputs with ESD protection at the jacks

### Power

* USB-C input with a pi filter on VBUS, and ESD protection on the USB data lines
* TLV76733 3.3 V regulator
* INA226 monitor measuring the power bank output through a 100 mΩ shunt

### User interface

* GC9A01 round display on SPI, with 3.3 V logic
* EC11 rotary encoder, mounted off-board in the enclosure
* Boot and reset buttons on the board
* Red and white power LEDs, which the solder jumpers can disconnect, and a yellow debug LED