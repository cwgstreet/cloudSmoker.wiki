### cloudSmoker_ver2 PCB Floorplan Recommendation

This floorplan organizes components to minimize trace lengths and separate noisy power/digital signals from sensitive analog temperature measurements.


| Section | Location | Components | Justification |
| :--- | :--- | :--- | :--- |
| **Top Edge** | Connectors | USB-C Port, 3.5mm/2.5mm Jacks | Physical access for cables. |
| **Top Left** | Power Entry | Fuse/Protection, LDO Regulator | Keeps high-current heat away from ADC. |
| **Top Right** | Analog Front-End | Thermistor Bias Resistors & Filter Caps | Minimizes distance between jacks and ADC. |
| **Center Right**| Precision Block | **ADS1115 ADC** | Located directly under analog filters. |
| **Center Left** | Monitoring | **INA219 Coulomb Counter** | Positioned between Regulator and ESP32. |
| **Bottom** | Logic/Radio | **ESP32-C3-WROOM-02U** | Centered to allow I2C/SPI fanning. |
| **Bottom Edge**| Antenna Area | U.FL Connector / Antenna | **KEEP CLEAR** of copper and traces. |

#### Visual Floorplan Concept

```text
[TOP EDGE - CONNECTOR ROW]
-------------------------------------------------------------------

|                                                                 |
| [USB-C]        [JACK:PIT]      [JACK:MEAT1]      [JACK:MEAT2]   |
|    |               |                |                 |         |
| [FUSE]         [-- ANALOG PASSIVES / FILTERING BLOCK --]        |
|    |               |                |                 |         |
| [REGULATOR]    [        ADS1115 PRECISION ADC         ]         |
|    |               |                                            |
| [INA219]       [------- I2C SHARED SENSOR BUS --------]         |
|    |                                                            |
|    |           [     ESP32-C3-WROOM-02U      ]                  |
| [RESET/BOOT]   [      (Pins 1-18 fanning)    ]      [STATUS LED]|
|                                                                 |
-------------------------------------------------------------------
[BOTTOM EDGE - ANTENNA CLEARANCE]
```

#### Routing Strategy Checklist:
1.  **Analog Isolation**: Keep the area under the **ADS1115** and the **Thermistor Jacks** clear of high-speed digital lines (like SPI or USB).
2.  **I2C Path**: Your **I2C Block (Pins 4-5)** on the ESP32 is on the top-left. The bus should travel "North" to the **INA219**, then "East" to the **ADS1115**.
3.  **USB Differential**: Route **IO18/IO19** as a parallel pair directly to the USB-C connector. Keep them away from the thermistor traces.
4.  **Grounding**: Use a solid Ground Plane on the bottom layer. If possible, keep the analog ground (under the ADC) "clean" by not letting the charging current from the USB-C pass through it.

## Strategic Placement Justification:

   1. The "Dirty" Side (Left):
   * Place the USB-C and Voltage Regulator on the left. This area handles the "noisy" power switching.
      * The INA219 sits right after the regulator to monitor the total system draw before it reaches the ESP32.
   2. The "Clean" Side (Right/Center):
   * Place the Thermistor Jacks along the top edge but away from the USB-C port to avoid EMI from the data lines.
      * The ADS1115 should be as close as possible to the jacks. This minimizes the length of the high-impedance analog traces, which act like tiny antennas for noise.
   3. The ESP32 Placement:
   * Keep the ESP32 centered or towards the bottom.
      * Crucial: Ensure the antenna area (the end with the U.FL connector or PCB trace) hangs off the board edge or has no copper/traces underneath it. This prevents the Wi-Fi signal from interfering with your ADC readings.
   4. The I2C Bridge:
   * Since your I2C block (Pins 4-5) is on the top-left of the module, the bus naturally travels "up" the board to reach the INA219 and then across to the ADS1115.
   
## Routing Tip for the ADS1115:
Create a "star ground" or a dedicated analog ground pour specifically under the thermistor filtering and the ADC. Only connect this "analog ground" to the main system ground at a single point (the ESP32 GND pin) to keep digital return currents out of your temperature readings.
Does this top-edge connector layout work for the enclosure you have in mind?

