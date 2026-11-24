

# cloudSmoker2 PCB Layout Placement & Routing Strategy 


## Primary Layout Goals

It has often been claimed that _"Effective component placement is 90% of successful routing."_  With this in mind, I spent a lot of time thinking about and iterating with AI to achieve as optimal component placement as possible.  My approach was to subdivide the PCB into functional areas that grouped components with like requirements and allowed me to provide as great as possible separation between noisy (say SPI) and sensitive (ADC) components as possible.

One of the great features with the Espressif ESP32 microcontrollers is the [**GPIO Matrix**](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/io_mux.html) which allows the user great freedom to remap the [board pinout](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Micontroller-Pin-Out).

A key objectives was to remap the ESP32 pins so the pinout is optimised to:
1. Keep high-impedance analog circuitry quiet
2. Keep SPI / USB / RF current loops compact
3. Maintain uninterrupted return-current paths
4. Minimise coupling between SPI display and thermistor ADC inputs
5. Minimise routing congestion around ESP32 fanout

---

# Recommended Functional Board Partitioning

To achieve this, it made sense to partition the board into four functional groups.

| Region | Function | Noise Class |
|---|---|---|
| Upper Right | USB-C + ESD + Debug | Noisy HF |
| Upper Left | SPI Display + Encoder | Fast Digital |
| Lower Left | Thermistor Analog Front-End | Sensitive Analog |
| Lower Right | Power + INA226 + I2C | Medium Noise |

---

# ESP32-C3-WROOM-02U Placement

The ESP32 microcontroller is the center of the board; however it's position is also dictated by antenna placement requirements although having an external U.FL antenna makes this less critical than ESP32 modules with on-board antennas.
## Recommended Position
- Slightly above board centre
- Antenna/U.FL facing top board edge
- GPIO orientation aligned with functional regions



---

# Upper Right — USB-C / ESD / UART Debug Region

## Place Here
- USB-C connector
- SRV05 USB ESD protection
- CC resistors
- UART Debug header
- Optional USB test access

## Layout Notes
- Keep USB D+ / D− short and tightly coupled
- Route USB pair on top layer if possible
- Maintain uninterrupted GND reference underneath
- Avoid vias if possible

## ESD Layout Rules
- Place SRV05 immediately behind USB connector
- Very short GND path to plane
- Add nearby stitching vias

---

# Upper Left — SPI Display Region

## Place Here
- Display connector/JST
- SPI series resistors
- Encoder connector
- Optional display ESD

## SPI GPIO Cluster (see 
| GPIO | Function |
|---|---|
| GPIO6 | SPI_SCK |
| GPIO7 | SPI_MOSI |
| GPIO8 | DISP_CS |
| GPIO9 | DISP_RST |
| GPIO10 | DISP_DC |
| GPIO4 | DISP_BL |

:warning: [**Final Pinout here**](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Micontroller-Pin-Out)

## Layout Notes
- Place 47Ω series resistors close to ESP32
- Keep SPI traces short
- Maintain solid GND underneath
- Minimise via transitions
- Keep SPI routing away from analog section

## SPI Signal Order
ESP32 → 47Ω resistor → trace → display connector

## Display Backlight
- DISP_BL is logic-only (onboard transistor on display module)
- Still avoid routing near ADC section

---

# Lower Left — Analog Thermistor Region

## Place Here
- Thermistor jacks/connectors
- ESD protection
- Precision divider resistors
- RC filters
- ADS1115
- Analog test points

## Preferred Signal Flow
Connector → ESD → Divider → RC Filter → ADS1115

## Critical Rule
Place RC filter components immediately adjacent to ADS1115 input pins.

## Analog Layout Rules

### DO
- Keep analog section compact
- Use local ground pour around ADC section
- Keep analog traces short
- Minimise loop area
- Keep ADC region physically isolated

### DO NOT
- Route analog traces under ESP32
- Route analog traces near antenna
- Route analog traces parallel to SPI_SCK
- Cross return-current bottlenecks

---

# Grounding Strategy

## Preferred Approach
- Continuous solid L2 ground plane
- No aggressive split grounds
- Use physical separation instead of split planes

## Important Principle
Protect return-current paths.

SPI and USB return currents flow directly beneath traces on L2.

Do not:
- Slot/cut GND beneath SPI
- Force returns around analog region
- Break GND under USB differential pair

---

# Lower Right — Power / INA226 / I2C Region

## Place Here
- TLV76733 regulator
- INA226
- Level shifters
- Bulk capacitors
- Current shunt resistor

## Layout Notes
- Keep 5V I2C local to ADC/power region
- Place level shifter near ADS1115 side
- Route only 3V3 I2C toward ESP32

## INA226 Rules
- Use Kelvin routing to shunt
- Avoid load current in sense traces
- Keep shunt traces short/direct

---

# Encoder Header Placement

## Recommended Region
- Upper-left or left-centre
- Near display connector/UI area

## Protection Recommendations
Near ESP32:
- 100–330Ω series resistors on encoder lines
- Optional debounce filtering

Especially important because:
- GPIO2 and GPIO9 are strap-sensitive

---

# Recommended PCB Stackup

| Layer | Purpose |
|---|---|
| L1 | Components + critical routing |
| L2 | Solid uninterrupted GND plane |
| L3 | Power distribution + secondary routing |
| L4 | Secondary routing + test points |



---

# Layer Routing Strategy
*  L1 (Signal): Put all sensitive Analog (PR1-PR4) and High-Speed (USB) here.
*  L2 (GND): Solid, unbroken plane.
*  L3 (Power): Use this for your 3.3V and 5V zones.
*  L4 (Signal): Put slow-speed digital  signals or rarely used signals here
    * slow-speed signals Rotary Encoder, LED signals, Display Backlight) 
    * Rarely used signals:  UART debug header Tx / Rx signals as these will be idle during normal board operation
    * I2C signals to completely isolate analog section from I2C digital pulses.  Strategy:  use level shifter to bridge 3V3 5V power plane rails

* [I2C routing tips](https://www.youtube.com/watch?v=sCHK3P5tn7s&list=PLXSyc11qLa1b9VA7nw8-DiLRXVhZ2iUN2&index=25):  
   * route through devices if possible rather than "stubs" (star routing)
   * low trace width (~0.2mm) to minimise capacitance
   * pull up resistor location not critical, usually close to controller
   * Keep SCL and SDA separated (3H rule); 

---

# Recommended Test Point Regions

## SPI / Digital
Top-side near display connector:
- TP_SPI_SCK
- Local GND TP

## Analog
Bottom-side near ADS1115:
- TP_PIT
- TP_MEAT1
- TP_MEAT2
- TP_MEAT3
- TP_AGND

## ESP32 / Power
Bottom-side near ESP32:
- TP_3V3
- TP_5V
- TP_EN
- TP_GPIO9
- Local GND TP

---

# Test Point Guidelines

## Analog TPs
- Use 1.0mm pads
- Minimal stub length
- Tiny exposed pads preferred

## Digital TPs
- 1.0mm pads generally sufficient

## GND / Power TPs
- 1.5mm preferred

## Bottom-Layer TPs
Preferred for:
- Analog
- Power
- Low-speed debug

---

# Likely Future Problem Sources

| Symptom | Likely Cause |
|---|---|
| ADC noise | Return-current contamination |
| Display glitches | SPI ringing |
| Unstable thermistor readings | Analog trace coupling |
| USB instability | ESD/ground geometry |
| Poor RF performance | Antenna keepout violation |
| Boot issues | Strap-pin contamination |

---

# Overall Design Philosophy

Use:
- Physical separation
- Compact current loops
- Clean return paths
- Localised functional regions

rather than:
- Excessive filtering
- Split grounds
- Complex routing workarounds


------

:warning: ToDO:  need to integrate the following with above text and clean up

# cloudSmoker2 Physical Layout & EMI Justification: 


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

