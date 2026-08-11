


# Microcontroller 



### cloudSmoker1

The original cloudSmoker was built around an **ESP8266** NodeMCU development board. At that time this was a good fit for the project. It provided Wi-Fi connectivity, enough processing power for the temperature monitoring and web interface, and could be readily obtained on a small and inexpensive development module.

The cloudSmoker1 hardware was deliberately simple - cobbled together development boards and peripheral modules. The ESP8266 was essentially the centre of a small temperature-monitoring system, with the thermistors connected through an external **ADS1115 ADC** with the ESP8266 handling the temperature calculations, control and Wi-Fi communications.

There was therefore no compelling reason to replace the ESP8266 simply because a newer microcontroller was available as it was doing the job.

However, cloudSmoker2 is intended to be more than a minor revision of the cloudSmoker1 electronics with a major goal to modernise and future-proof it for the next cycle. The hardware is being redesigned around a proper PCB, a better display and rotary encoder, improved thermistor measurement, USB-C, an external Wi-Fi antenna and a more integrated enclosure. This provided an opportunity to revisit the microcontroller rather than carry the original architecture forward unchanged.  

### Why change the microcontroller?

As discussed above, the main reason for moving away from the ESP8266 is not processing performance. The cloudSmoker2 application does not require a particularly powerful processor.

CloudSmoker2 requirements:

* Wi-Fi remains an essential part of the design.
* A local colour display is required.
* A rotary encoder and other user-interface signals need additional GPIO.
* USB connectivity is useful for programming and servicing.
* The PCB should be compact and suitable for JLCPCB assembly.
* The design should have a reasonable amount of GPIO and peripheral capability available for future changes.
* Power consumption should remain reasonable for a small USB-powered device.
* The microcontroller should be available as a module rather than requiring a discrete RF design.

The cloudSmoker2 design also provides an opportunity to move to a more current Espressif platform rather than designing another generation around the now much older ESP8266 architecture.  Although the 16-bit ESP8266 microcontrollers remain available, they are considered _**obsolete for new designs**_ having been replaced by greatly improved and ever expanding family of 32-bit ESP32 microcontrollers. 

### Alternatives considered

A conventional **ESP32** was an obvious alternative. It provides considerably more processing capability and peripherals than the ESP8266 and has a mature ecosystem.

The problem was that much of that additional capability was unnecessary for cloudSmoker. The application is fundamentally a relatively slow temperature-monitoring and control system. It does not require a large number of high-speed peripherals or substantial processing power.

The larger ESP32 devices also tend to come with more GPIO and functionality than the design needs, while generally requiring a larger module and potentially more power. There is little benefit in selecting a substantially larger device simply because it has more capability.

The **ESP32-S3** is an attractive option because it is a newer and more capable ESP32-family device with additional peripherals and processing capability. Again, however, most of that capability is unnecessary for this application. The additional resources did not justify the larger and more capable device for a temperature monitor whose computational requirements are modest.

The **ESP32-C3** was a better match for the actual requirements. It is a modern ESP32-family device, retains the important Wi-Fi capability, has sufficient GPIO and peripherals for the cloudSmoker2 design, and is available in a small module.  Importantly, it is well stocked by JLCPCB. 


Feature | ESP8266 | ESP32 (classic) | ESP32-C3
-- | -- | -- | --
WiFi reliability | ❌ weak antenna | ✅ better | ✅ best (with U.FL)
USB complexity | medium | high | ⭐ very low
GPIO count | medium | high | medium
Power consumption | medium | higher | lower
Future-proofing | ❌ | ⚠️ | ✅

### ESP32-C3-WROOM-02U

Consequently, the **ESP32-C3-WROOM-02U** was selected for cloudSmoker2. 

The C3 provides substantially more capability than cloudSmoker requires while remaining a relatively small and inexpensive module. This gives the cloudSmoker2 design plenty of processing margin without selecting a substantially larger microcontroller simply for the sake of unnecessary additional performance.

The **WROOM-02U** variant was selected because it provides an external antenna connection. This is particularly useful for cloudSmoker because 1) the electronics will be installed inside a printed enclosure and the Wi-Fi antenna can be positioned externally rather than relying entirely on a PCB antenna inside the enclosure and 2) wifi performance of cloudSmoker1 did not meet my home requirements, forcing me to move my barbecue grill to get signal.

The C3 also provides the peripherals needed by the Ver2 design, including the interfaces required for the external ADC, display and user controls. The temperature calculations are computationally trivial for the device, even though the ESP32-C3 does not provide hardware floating-point support. The Steinhart-Hart calculation uses `double`, but temperature calculations are performed at a very low rate compared with the processor's available capacity, so software floating-point is not a practical limitation.

Finally, the more contemporary C3 has many nice to have features like improved power performance, USB-C and integrated debugging / JTAG over USB. 

### C3 Selection 

The decision was therefore less about choosing the most powerful ESP32 and more about choosing the smallest device that comfortably meets the cloudSmoker2 design requirements.

In summary, the ESP32-C3-WROOM-02U provides:

* Wi-Fi connectivity inherited from the ESP32 family
* Sufficient GPIO for the Ver2 hardware
* SPI capability for the local display
* I²C for the external ADS1115 ADC
* USB connectivity through the supporting hardware
* External antenna capability through the WROOM-02U module
* More than enough processing capacity for the temperature calculations and user interface
* A small module suitable for the 70 × 70 mm PCB
* A current and well-supported Espressif platform

In comparison with the Ver1 ESP8266, the C3 is not being used because cloudSmoker suddenly requires substantially more processing power. It is being used because the Ver2 hardware has evolved into a more complete instrument, and the C3 provides the required interfaces and connectivity in a small modern module.

The final choice was therefore a balance between **capability, physical size, power consumption, peripheral availability and cost**, rather than simply selecting the highest-performance ESP32 available.




