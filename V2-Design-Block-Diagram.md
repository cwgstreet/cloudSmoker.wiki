# cloudSmoker_Ver2 Functional Block Diagram

```mermaid
graph LR
    %% Power Section
    subgraph Power_System [Power Supply]
    PB[Power Bank] --> USB[USB-C]
    USB --> PR[Power Regulation]
    end

    %% Input Section
    subgraph Sensing [Analog Front-End]
    T1[Thermistor 1<br><i>Pit Probe</i>] --> SC[Signal Conditioning<br><i>Voltage Follower / Buffer</i><br><i>Low Pass Filter</i>]
    T2[Thermistor 2<br><i>Meat 1</i>] --> SC
    T3[Thermistor 3<br><i>Meat 2</i>] --> SC
    T4[Thermistor 4<br><i>Meat 3</i>] --> SC

    SC --> ADC[ADC]

    end

    %% Main Logic (Central Hub)
    MCU{Microcontroller<br><i>ESP32-C3</i>}

    %% Connections to Central Hub
    PR --> MCU
    ADC --> MCU

    %% Interaction Section (UI)
    subgraph UI_Module [User Interface]
    DIM[Display / Input]
    end

    %% Bidirectional UI Link
    MCU <--> DIM

    %% Styling for visual clarity
    style MCU fill:#f9f,stroke:#333,stroke-width:2px
    style PR fill:#dfd,stroke:#333
    style SC fill:#dfd,stroke:#333
    style UI_Module fill:#e1f5fe,stroke:#01579b
    style Sensing fill:#fff4dd,stroke:#d4a017

```
---

## Module (Key Component) Details
* **Power Input Source:**  Commercial Nitecore NB1000 5V Power Bank
* **USB-C:** USB-CConnector USB2.0 Connector for Power and Flash Programming
   * **ESD Protetection:** ProTek Devices SRV05-4-P-T7 
* **Power Regulation:** Buck Convertor Silergy Corp SY8089A1AAC configured to output 3.3V
* **Thermistors:** Four Maverick ET-732/733 Temperature Probes with 6ft leads (Semitek model GT-2 high impedance thermistor, R25 = 1 Mohm)
   * Thermistor Signal Conditioning: RF Low Pass Filter designed at 16 Hz cut-off (R = 100k ohm, C = 0.1 mF)
* **Microcontroller:** ESP32-C3-WROOM-02U module with external antenna
* **ADC:** Two ADS1115 (four thermistors and battery voltage monitor)
* **User Interface:**
   * **Display:**  to be determined (LCD / OLED / TFT)
   * **Switch:** (if not touchscreen display)  KY-40 Rotary Encoder
