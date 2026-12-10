# Parts List - cloudSmoker2 (Ver2f) 

From the outset, cloudSmoker2 was designed for JLCPCB PCB fabrication and assembly services. 

Component selection was strongly influenced by JLCPCB part availability and the desire to minimise component assembly costs. Where practical, JLCPCB _**Basic**_ parts were preferred over _**Extended**_ parts to minimise assembly surcharge fees while maintaining the performance required for accurate thermistor measurement, low-power operation and reliable USB-C connectivity.  Note that JLCPCB also has a _**preferred extended**_ component type where they waive the extra assembly fees charged on extended parts so these were selected where possible in preference to _**Extended**_ parts. 

Datasheets are available through JLCPCB by searching on the JLCPCB / LCSC part number (although often in Chinese! :grinning:) or simply perform a general search on the component name.

---

## PCB Assembly BOM (JLCPCB)

The following components are supplied and assembled by JLCPCB.

- [ ] TODO: Fix component functions below
- [X] TODO: Fix Builder Supplied parts table below

| Function | Component | Part Number | JLCPCB Part No. | Qty |
|----------|----------|----------|----------|-----:|
| Microcontroller | ESP32-C3 Wi-Fi / BLE Module | ESP32-C3-WROOM-02U-N4 | C2926676 | 1 |
| External ADC | ADS1115 16-bit ADC | ADS1115IRUGR | C2651328 | 1 |
| Power Monitor | INA226 Current / Voltage Monitor | INA226AIDGSR | C49851 | 1 |
| 3.3 V Regulator | TLV76733 LDO | TLV76733DGNR | C2873382 | 1 |
| USB-C Connector | USB-C Receptacle | GT-USB-7010ASV | C2988369 | 1 |
| ESD Protection | USB / I/O ESD Array | SRV05-4-P-T7 | C85364 | 2 |
| I²C Level Shifter | N-MOSFET | BSS138 | C7420339 | 2 |
| Thermistor Bias | 120 kΩ 0.1% Resistor | PTFR0603B120KP9 | C351687 | 4 |
| State of Charge Monitoring| I2C current shunt and power monitor  |TI INA226| C49851 | 1|
| Current Sense | 100 mΩ Shunt Resistor | RLP25FEER100 | C160587 | 1 |
| USB-C CC Resistors | 5.1 kΩ Resistor | 0603WAF5101T5E | C23186 | 4 |
| I²C Pull-Up | 2.2 kΩ Resistor | 0603WAF2201T5E | C4190 | 1 |
| Logic Pull-Ups/ Low pass filter | 10 kΩ Resistor | 0603WAF1002T5E | C25804 | 9 |
| LED Current Limit | 1 kΩ Resistor | 0603WAF1001T5E | C21190 | 1 |
| Series Protection | 22 Ω Resistor | 0603WAF220JT5E | C23345 | 5 |
| Series Protection | 10 Ω Resistor | 0603WAF100JT5E | C22859 | 2 |
| Current Sense Interface | 100 Ω Resistor | 0603WAF1000T5E | C22775 | 1 |
| Configuration Link | 0 Ω Jumper | 0603WAF0000T5E | C21189 | 1 |
| Decoupling | 100 nF Capacitor | CC0603KRX7R9BB104 | C14663 | 3 |
| Signal Filtering | 470 nF Capacitor | CC0603KRX7R9BB474 | C1623 | 2 |
| Decoupling | 1 µF Capacitor | CL10A105KB8NNNC | C15849 | 6 |
| Bulk Decoupling | 2.2 µF Capacitor | CL10A225KO8NNNC | C23630 | 1 |
| Bulk Decoupling | 10 µF Capacitor | CL21A106KAYNNNE | C15850 | 1 |
| User Button | Tactile Pushbutton | TS-1187A-B-A-B | C318884 | 2 |
| Status LED | Red LED | KT-0603R | C2286 | 1 |
| Status LED | White LED | 0603 White LED | C2290 | 1 |
| Status LED | Yellow LED | FC-1608YXK-585F08 | C89811 | 1 |

---

## Builder-Supplied Parts

The following components are **not supplied by JLCPCB assembly** and must be sourced separately.

| Component | Notes | Source |
|------------|------------|-----|
| Temperature Probes | Maverick ET-732 / ET-733 **compatible** probes <br> :warning: **temp probes must be based on 1 MΩ (1E06) NTC thermistor, β (25/85) = 4608K** | [Kitchen Supply USA](https://kitchensupply.com/products/maverick-replacement-probes?srsltid=AY6E960INwnhdyqif7BbmyhLjBTvzzFyER3D5xigCUoob6ied73zTvq0)|
| Probe Input Jacks | Same Sky CP1-2502-ND 2.5mm switched mono panel audio jack <br>(2.5 mm panel / enclosure mounted switched audio jacks) |[Digikey](https://www.digikey.com.au/en/products/detail/same-sky-formerly-cui-devices/MJ1-2502/2071259)
| External Wi-Fi Antenna | TE Connectivity Linx ANT-2.4-LCW-RPS-ND <br> (RP-SMA compatible 2.4 GHz RP-SMA antenna 2dbm minimum)|[Digikey](https://www.digikey.com.au/en/products/detail/te-connectivity-linx/ANT-2-4-LCW-RPS/9607800)
|Antenna Cable | SparkFun Electronics 1568-18569-ND cable, 150mm <br> (U.Fl to RP-SMA cable, 75 to 150mm)|[Digikey](https://www.digikey.com.au/en/products/detail/sparkfun-electronics/18569/15652895)
| USB Cable | USB-A to USB-C or USB-C to USB-C |
| Power Source | USB power bank (suggest 5-10,000 mAh) or USB power supply |
| Enclosure | Custom designed 3D-printed PTEG enclosure |
| Display |GC9A01 Driver IC 1.28" TFT, 240×240px resolution, RGB Colors: 65K/262K, 4-wire SPI <br> :warning: **3.3-5V compatible with level shifting (Waveshare or fully compatible clone); select carefully as majority of Chinese clones are only 3V3, not 3.3 to 5V compatible!)** | [AliExpress](https://www.aliexpress.com/item/1005012154828592.html?spm=a2g0o.order_list.order_list_main.10.37331802Rh8I5G)
| Rotary Encoder / Switch | EC11 based module |[AliExpress](https://tinyurl.com/3965aabu)
| Mounting Hardware | M3 Screws, inserts, spacers, standoffs as required |
| Carrying Case | EVA padded case 27x12x7cm| [AliExpress](https://www.aliexpress.com/item/1005011785095302.html?spm=a2g0o.order_list.order_list_main.5.420618026lipPj)

---

## Major Functional Blocks

### ESP32-C3 Microcontroller

The ESP32-C3-WROOM-02U provides:

- Wi-Fi connectivity
- Bluetooth LE connectivity
- Main application processing
- Web server functionality
- Communication with peripheral devices via I²C and SPI

### Thermistor Measurement System

The temperature sensing subsystem consists of:

- ADS1115 16-bit ADC
- Four 0.1% precision 120 kΩ bias resistors
- RC input filtering
- High-impedance probe interfaces

The design is optimised for Maverick ET-732 / ET-733 probes employing the 1 MΩ / β(25/85) = 4608K Semitec 105GT-2 thermistor.  

Maverick Brand (now owned by [Kitchen Supply USA](https://kitchensupply.com/products/maverick-replacement-probes?srsltid=AY6E960INwnhdyqif7BbmyhLjBTvzzFyER3D5xigCUoob6ied73zTvq0)) Compatible Probes Model Numbers:

|Probe Model| Description|  |
| --- | ---| ---- |
|PR-01 | 6 foot food probe| Tested :heavy_check_mark: |
|PR-002 | 6 foot BBQ (Pit) probe|Tested :heavy_check_mark:|
|PR-022 |6 foot waterproof hybrid probe|
PR-025 |6 foot waterproof hybrid probe with handle|
PR-026 | 3 foot food probe|
PR-028 | 3 foot smoker probe|
PR-001 | 6 foot food probe|

:warning: 
**Do not substitute a lower impedance thermistor, for example, 100kΩ / 10kΩ for the design 1 MΩ thermistor temperature probe!**  Any temperature probe substitution may require a redesign of bias resistors and firmware revisions.

**Substitution Possibility:** [Stanboil Replacement Meat probes (2), part Z020-72-SR](https://www.amazon.com/Stanbroil-Temperature-Thermometer-Replacement-IVA-WLTHERM/dp/B07RFVDCH8/ref=sr_1_1?dib=eyJ2IjoiMSJ9.ffDlYKP8GbSsrmYjfMhrB4_dGxsKhX07UFusi6icg1YSdBQhCuUa2f0JvEwBkDPfjqPPUIimhBX14Mi4gN4OqQ.F1-G4QpcUxYototltTpqkLDab3AlZ3E0ZWsZahk8tjk&dib_tag=se&keywords=maverick%2Bet-732%2Breplacement%2Bprobes&qid=1785721500&sr=8-1&th=1)

Untested with cloudSmoker2, and I could not obtain a datasheet.  However Stanboil customer support confirmed that the probe thermistor properties are R25 = 1 MΩ and Beta (25/85) = 4608K which should be compatible with the Maverick ET-732/733 probes and a drop-in replacement for cloudSmoker2.  If used, it is highly recommended to undertake a thermistor calibration process. 

### Power System

The power subsystem consists of:

- USB-C 5V power input
- ESD protection circuitry
- PI filter for 5V rail stability 
- TLV76733 low-noise 3.3 V regulator
- INA226 current and voltage monitor
- 100 mΩ current shunt resistor


This arrangement provides both low-noise analogue performance and detailed power monitoring.

### User Interface

The board provides:

- Display:  GC9A01 1.28" Round TFT 
- EC11 Rotary Encoder / Switch module
- Two on-board PCB push buttons for reset / flash
- Red, white and yellow status LEDs
- Browser-based Wi-Fi user interface

