# cloudSmoker Ver2 Parts List

From project conception, cloudSmoker-Ver2 was designed  to utilise [**JLBPCB**](https://jlcpcb.com/) board fabrication **and** assembly services.  Consequently, part design selection was influenced by JLCPCB current part availability and cost, where (lower cost) _basic parts_ were preferred over _extended parts_ (which attract a USD3 handling fee) and consignment parts were avoided.

In practice, this involved identifying ideal components based upon design criteria and then iteratively investigating substitute components that met design criteria.  

<br>


|Module |Component|Part| JLCPCB Part Number| Cost (USD)| Datasheet
|---------|----|-------------------|---------|-----------|------|
Microprocessor / Wireless|Microcontroller|ESP32-C3-WROOM-02U| C2926676| $|   [Esperiff](https://docs.ai-thinker.com/_media/esp8266/docs/esp-12f_product_specification_en.pdf)  |


### Project Bill of Materials

<details>
<summary><b>Microcontroller Parts</b> (Click to expand)</summary>


| Part | Source | Price |
| :--- | :--- | :--- |
| ESP32-C3 | [Mouser](url) | $4.50 |
| AMS1117-3.3 | [LCSC](url) | $0.20 |

</details>

<details>
<summary><b>Analog Front-End</b> (Click to expand)</summary>

_**test example below**_
| Part | Source | Price |
| :--- | :--- | :--- |
| ADS1115 | [DigiKey](url) | $6.00 |
| 10uF Cap | [LCSC](url) | $0.05 |

</details>
Another test:

<br>


```mermaid
graph LR
    V_IN[5V DC Input] --> LDO[LM3940 Regulator]
    LDO --> ESP32[ESP32-C3]
    LDO --> Filter[RC Filter]
    Filter --> ADS[ADS1115 ADC]
    ESP32 <--> ADS
    T1[Thermistor 1] --> ADS
    T2[Thermistor 2] --> ADS
    T3[Thermistor 3] --> ADS
    T4[Thermistor 4] --> ADS

