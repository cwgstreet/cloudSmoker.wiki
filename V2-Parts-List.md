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


<br>

To edit your diagram later, just follow this simple anatomy. Every Mermaid block on GitHub must follow this three-part structure:
1. The Wrapper (The "Envelope")
You must wrap everything in triple backticks.

    Opening: Three backticks followed immediately by mermaid (no spaces).
    Closing: Three backticks on their own line.

2. The Declaration (The "Type")
The very first line inside the backticks tells Mermaid what kind of chart to draw.

    graph LR — A flowchart running Left to Right.
    graph TD — A flowchart running Top Down.

3. The Logic (The "Connections")
This is where you define your components and how they link.

    ID[Label]: Use a short ID (like LDO) and put the readable text in brackets [LM3940].
    Arrows: Use --> for one-way flow or <--> for two-way communication (like I2C).
    Lines: Each connection should generally be on its own line for easy reading.

Example for your reference:
text

```mermaid
graph LR
    ID1[Display Name] --> ID2[Next Component]
    ID2 <--> ID3[Two-way Link]

Use code with caution.


### Pro-Tip: Adding Comments
If you want to leave notes for yourself inside the code that **won't** show up on the diagram, start the line with two percent signs:
`%% This is a comment and will be hidden`

To colour-code your diagram, you use the style command at the bottom of your code block. You reference the ID of the node (the short name) and then assign CSS-like properties.
Here is the updated code with colour coding for Power, Logic, and Sensors:
text

```mermaid
graph LR
    V_IN[5V DC Input] --> LDO[LM3940 Regulator]
    LDO --> ESP32[ESP32-C3]
    LDO --> Filter[RC Filter]
    Filter --> ADS[ADS1115 ADC]
    ESP32 <--> ADS
    T1[Thermistor 1] --> ADS
    T2[Thermistor 2] --> ADS

    %% Style Definitions (ID fill:color,stroke:color,stroke-width:px)
    style V_IN fill:#f96,stroke:#333
    style LDO fill:#f96,stroke:#333
    
    style ESP32 fill:#69f,stroke:#333,color:#fff
    
    style ADS fill:#9f9,stroke:#333
    style Filter fill:#9f9,stroke:#333
    style T1 fill:#9f9,stroke:#333
    style T2 fill:#9f9,stroke:#333

Use code with caution.


### How the Syntax Works:
1.  **`style [NodeID]`**: This targets the specific box you want to change.
2.  **`fill:#hex`**: Changes the background colour of the box.
3.  **`stroke:#hex`**: Changes the border colour.
4.  **`stroke-width:2px`**: Makes the border thicker.
5.  **`color:#hex`**: Changes the **text** colour inside the box (useful if you use a dark background and need white text).

### Quick Cheat Sheet for Wiki Colours:
*   **Power (Orange):** `#f96`
*   **Logic/MCU (Blue):** `#69f`
*   **Sensors/Analog (Green):** `#9f9`
*   **Alerts/Errors (Red):** `#f66`

**Proactive Follow-up:** Do you want to know how to create a **"Class"** so you can apply one style to all thermistors at once instead of styling them individually?



