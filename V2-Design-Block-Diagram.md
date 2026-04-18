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