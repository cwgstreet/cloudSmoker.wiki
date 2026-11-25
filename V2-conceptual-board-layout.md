
# PCB Layout Placement & Routing 

## 1. Primary Layout Goals

It has often been claimed that *"Effective component placement is 90% of successful routing."* With this in mind, I spent a lot of time thinking about and iterating on component placement to achieve the best layout possible.

My approach was to subdivide the PCB into functional areas, grouping components with similar requirements. This allowed me to provide as much physical separation as possible between noisy digital circuitry (such as SPI) and the more sensitive analog circuitry used for thermistor measurements.

One of the great features of the Espressif ESP32 microcontrollers is the [**GPIO Matrix**](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/io_mux.html), which gives the designer considerable freedom to remap the [board pinout](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Micontroller-Pin-Out).

This flexibility allowed me to group components and then allocate GPIOs according to the physical layout rather than simply accepting the default pin assignments.

My main objectives were to:

1. Keep the high-impedance analog circuitry as quiet as possible.
2. Keep SPI, USB and other high-frequency current loops compact.
3. Maintain uninterrupted ground return-current paths.
4. Minimise coupling between the SPI display and thermistor ADC inputs.
5. Minimise routing congestion around the ESP32 fanout.
6. Keep power distribution and switching currents away from sensitive analog circuitry.

The following sections describe the placement strategy and the reasoning behind it.

---

## 2. Functional Board Partitioning

I found it useful to think of the PCB as a number of functional regions, each with its own layout requirements.

The initial partitioning was:

| Region | Function | Noise Class |
|---|---|---|
| Central | ESP32 microcontroller| Noisy - switching / wifi  |
| Upper Right | USB-C, ESD protection and UART debug | High-frequency digital |
| Upper Left | SPI display, encoder and user interface | Fast digital |
| Lower Left | Power distribution, INA226 and I2C | Medium noise |
| Lower Right | Thermistor analog front-end and ADS1115 | Sensitive analog |

The thermistor connectors are positioned along the right-hand edge of the board to provide convenient access to the probe cables.

These regions are not intended to be electrically isolated from one another. The objective is to keep components with similar requirements together, minimise unnecessary interconnections and avoid routing noisy signals through sensitive areas.

The actual component placement is also influenced by connector accessibility, mechanical constraints and the available routing space.

---

## 3. Central: [ESP32-C3-WROOM-02U]

The ESP32 is effectively the central heart of the board, and its position has a significant influence on the routing of almost everything else.

Antenna placement is another key consideration. Fortunately, the ESP32-C3-WROOM-02U uses an external U.FL antenna, making placement somewhat less restrictive than modules with an onboard PCB antenna.

My preferred arrangement was to:

- Position the ESP32 slightly above the centre of the board.
- Orient the U.FL connector towards the top board edge.
- Align the GPIO connections with their respective functional regions.
- Keep the USB and SPI connections as direct as possible.
- Maintain a continuous ground reference beneath the module.

The external antenna also means that I don't need to reserve a PCB antenna keepout area, although the antenna cable and connector still need sufficient mechanical clearance.

### Grounding and EMI

The ESP32 is one of the principal sources of digital switching activity on the board. Its Wi-Fi radio also produces relatively high-frequency currents.  A solid, uninterrupted ground reference is therefore particularly important.  

Another important decisions in the PCB design was to use a continuous ground plane rather than attempting to create separate analog and digital ground planes.  My research suggested that separating analog and digital grounds often creates far more issues than it solves.  My objective was to maintain a short, low-inductance return path rather than forcing currents to travel around gaps or other obstructions in the ground plane.

I chose a [four-layer stackup](https://github.com/cwgstreet/cloudSmoker/wiki/V2-board-design) with a dedicated ground plane on Layer 2. This provides an accessible low-impedance return path for signals routed on the outer layers.

Where practical, I also used stitching vias adjacent to the ESP32 ground connections to connect the ground plane to local ground copper. Four or more strategically positioned vias was a reasonable starting point, subject to the actual module footprint and available space.



## 4. Upper Right: [USB-C / ESD / UART Debug Region]

### Components

- USB-C connector (GT-USB-7010A5V)
- SRV05 USB ESD protection
- USB-C CC resistors
- UART debug header
- Optional USB test access

### D+/D- differential pair calculator    

USB D+ and D- are high-speed differential signals and need to be treated accordingly.  I used the [JLCPCB online Impedance calculator](https://jlcpcb.com/pcb-impedance-calculator/) to determine differential pair routing specifications.

**Calculator Inputs:**
* 4 Layer board (SIG / GND / POWER / SIG)
* PCB Thickness: 1.6mm
* Inner Cooper Weight: 0.5Oz
* Outer Copper Weight: 1Oz


**Calculator Results:**
|Impedance (Ω) |Type|Signal Layer|Top Ref|Bottom Ref|Trace Width|Trace Spacing|Impedance trace to copper|
|---|---|---|---|---|---|---|---|
|90|Differential Pair (Non coplanar)|L 1|/|L 2|0.2863|0.2032|/|

### USB Routing
The main layout / routing requirements are:
- Route D+ and D- as a 90Ω differential pair using the spacing parameters determined above.
- Keep the traces short and closely coupled.
- Maintain consistent trace geometry.
- Route over a continuous ground reference.
- Avoid unnecessary vias and changes in direction.
- Avoid crossing gaps or splits in the ground plane.

Where practical,USB differential pair was routed on Layer 1, directly above the Layer 2 ground plane.

The USB traces should take a direct path towards the USB-C connector, preferably exiting the ESP32 area towards the top edge of the PCB. This also helps keep the USB routing away from the sensitive thermistor circuitry.

The final trace width and spacing was checked against the actual PCB stackup and JLCPCB manufacturing parameters to ensure that the required differential impedance was achieved.

**As-Routed length check:**
* D+ routed length: 26.3501 mm
* D- routed length: 26.3501 mm
* 0.00% length difference


### ESD Protection

The SRV05 protection device was positioned immediately behind the USB connector, with the shortest possible connection between the connector and protection device.

The ground connection from the SRV05 was also kept short and direct, with nearby stitching vias connecting it to the ground plane.  The design goal is to give ESD currents a low-impedance path to ground before they can propagate further into the board.

---

## 5. Upper Left: [SPI Display and Encoder Region]

### Components

- Display connector
- SPI series resistors
- Rotary encoder connector
- Reset and boot switches
- Optional display ESD protection

### SPI GPIO Assignment

The display uses the following ESP32 GPIO assignments:

| GPIO | Function |
|---|---|
| GPIO6 | SPI_SCK |
| GPIO7 | SPI_MOSI |
| GPIO8 | DISP_CS |
| GPIO9 | DISP_RST |
| GPIO10 | DISP_DC |
| GPIO4 | DISP_BL |

:warning: [**Refer to the final microcontroller pinout here**](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Micontroller-Pin-Out).

### SPI Routing

SPI_SCK is particularly important because it is the fastest switching signal in this group and has the greatest potential to introduce unwanted coupling into nearby circuitry.

I used 47Ω series resistors on the SPI signals to help control edge rates and reduce ringing.

The preferred signal arrangement is:

`ESP32 → 47Ω series resistor → display connector`

The series resistors were placed as close to the ESP32 GPIO outputs as possible.

Other layout considerations:

- SPI traces kept as short as possible.
- Maintain a solid ground reference underneath.
- Minimise via transitions.
- Avoid routing SPI signals through the analog section.
- Avoid running SPI_SCK parallel to high-impedance analog traces.

The objective is to keep the SPI signal loops compact and minimise both radiated and conducted interference.

### Display Backlight

DISP_BL is a logic-level control signal. The display module contains its own backlight transistor, so the ESP32 is not directly driving the backlight current.

Nevertheless, I have kept this signal within the display region rather than routing it through the analog section.

### Encoder Placement

The rotary encoder is part of the user interface, so its connector belongs in the upper-left region, close to the display connector.

I have also allowed for series resistance on the encoder GPIO lines, typically 100–330Ω, if required to reduce switching transients.

Note that GPIO2 and GPIO9 are ESP32-C3 are strapping pins, so care is needed when connecting external circuitry to these GPIOs. In particular, the encoder and display reset circuitry must not interfere with the required boot-time logic levels.

---

## 6. Lower Right: [Analog Thermistor Front-End]

This is probably the most important region of the PCB from a measurement accuracy perspective.

The Maverick thermistor probes use 1MΩ nominal thermistors, which means the associated bias circuitry has relatively high source impedance.

At these impedance levels, relatively small leakage currents can introduce measurement errors. Even fingerprints, flux residue or contamination on the PCB can become significant.

For this reason, I wanted to keep the analog circuitry compact and physically separated from the digital switching circuitry.

### Components

- Thermistor connectors
- Input ESD protection
- Precision bias/divider resistors (PR1–PR4)
- RC filter capacitors
- ADS1115 ADC
- Analog test points

### Preferred Signal Flow

The general signal path is:

`Thermistor connector → ESD protection → Precision bias circuit → RC filter → ADS1115`

The precision bias resistors and associated ADC input circuitry was positioned as close together as practical.  In particular, the RC filter components were placed immediately adjacent to the ADS1115 input pins.

This minimises the length of the sensitive analog connections and reduces the opportunity for unwanted signal coupling.

### Analog Routing Guidelines

I kept the following guidelines in mind when laying out and routing this key section:

**DO:**

- Keep the analog section compact.
- Keep the connections between PR1–PR4 and the ADS1115 as short as possible.
- Route sensitive analog signals on Layer 1 where practical.
- Minimise the area of sensitive signal loops.
- Maintain a clean local ground reference.
- Keep analog traces away from SPI_SCK and other fast digital signals.
- Ensure the PCB is thoroughly cleaned after soldering.

**DO NOT:**

- Route sensitive analog traces underneath the ESP32 module.
- Route analog traces near the antenna connection.
- Run analog traces parallel to SPI_SCK.
- Route sensitive signals across ground-plane bottlenecks.
- Introduce unnecessary vias or long stubs.

### Ground Guarding

Where board space allows, a grounded copper guard around particularly sensitive analog traces can provide some additional protection against electric-field coupling.

However, with 1MΩ thermistors, PCB surface leakage is also an important consideration. A ground guard is not a substitute for adequate clearance and good PCB cleaning practices.

The most important thing is to keep the high-impedance connections short, clean and physically separated from noisy digital circuitry.

### ADS1115 Placement

The ADS1115 was positioned within the analog region, close to the precision bias resistors and RC filter components.

The ADC is powered from the 5V rail, as in the original cloudSmoker design.

Its I2C interface is therefore part of the 5V domain, with level shifting used to interface with the ESP32's 3.3V GPIOs.

---

## 7. Lower Left: [Power / INA226 / I2C Region]

This region contains the power distribution circuitry and the INA226 current monitor.

Although these components are not particularly sensitive in the same way as the thermistor front-end, their switching and load currents can potentially introduce noise into the ground and power distribution networks.

Keeping them together makes it easier to manage these currents locally.

### Components

- TLV76733 3.3V regulator
- INA226 current monitor
- Current shunt resistor
- I2C level shifting circuitry
- Bulk and local decoupling capacitors

### Power Distribution

The 5V and 3.3V supplies are distributed using a split power plane on Layer 3.

The regulator and its associated input/output capacitors were kept close together, following the manufacturer's recommended layout.

Local decoupling capacitors were positioned close to the supply pins of the relevant ICs.

### I2C Routing

The ADS1115 operates in the 5V domain, whereas the ESP32 operates at 3.3V.

The level shifter provides the interface between these two voltage domains.

My preferred arrangement was to keep the 5V side of the I2C interface local to the ADC/power region and route the 3.3V side towards the ESP32.

This also provides an opportunity to keep the I2C digital signals away from the sensitive thermistor inputs.

Some useful I2C routing considerations:

- Avoid unnecessary stubs and star connections.
- Where practical, route through devices rather than creating long branches.
- Keep the total bus capacitance within the I2C specification.
- Position pull-up resistors with consideration for the relevant bus segment and its capacitance.
- Avoid running I2C traces alongside sensitive analog signals.

For additional background, see this [I2C routing discussion](https://www.youtube.com/watch?v=sCHK3P5tn7s&list=PLXSyc11qLa1b9VA7nw8-DiLRXVhZ2iUN2&index=25).

### INA226 Current Measurement

The INA226 measures the voltage across the current shunt resistor, so the layout of the shunt connections is important.

Kelvin connections to the shunt resistor are mandatory.

In practice, this means taking the voltage-sense connections directly from the shunt resistor terminals rather than allowing the load current path to introduce additional voltage drops into the measurement.

Keep the sense traces short, direct and separated from the high-current path wherever practical.

---

