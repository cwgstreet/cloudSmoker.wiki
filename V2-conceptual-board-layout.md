Note: AI generated recommendations after lengthy discussion:

# cloudSmoker_v2 — PCB Placement & Routing Strategy Summary

## Primary Layout Goals

1. Keep high-impedance analog circuitry quiet
2. Keep SPI / USB / RF current loops compact
3. Maintain uninterrupted return-current paths
4. Minimise coupling between SPI display and thermistor ADC inputs
5. Respect ESP32 antenna keepout constraints
6. Minimise routing congestion around ESP32 fanout

---

# Recommended Functional Board Partitioning

| Region | Function | Noise Class |
|---|---|---|
| Upper Right | USB-C + ESD + Debug | Noisy HF |
| Upper Left | SPI Display + Encoder | Fast Digital |
| Lower Left | Thermistor Analog Front-End | Sensitive Analog |
| Lower Right | Power + INA226 + I2C | Medium Noise |

---

# ESP32-C3-WROOM-02U Placement

## Recommended Position
- Slightly above board centre
- Antenna/U.FL facing top board edge
- GPIO orientation aligned with functional regions

## Antenna Keepout Rules
- No copper under antenna
- No traces under antenna
- No ground pours under antenna
- No thermistor traces under antenna
- No SPI routing beneath antenna region
- Prefer keepout on all layers

---

# Upper Right — USB-C / ESD / Debug Region

## Place Here
- USB-C connector
- SRV05 USB ESD protection
- CC resistors
- Debug header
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

## SPI GPIO Cluster
| GPIO | Function |
|---|---|
| GPIO6 | SPI_SCK |
| GPIO7 | SPI_MOSI |
| GPIO8 | DISP_CS |
| GPIO9 | DISP_RST |
| GPIO10 | DISP_DC |
| GPIO4 | DISP_BL |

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

# Encoder Placement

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

