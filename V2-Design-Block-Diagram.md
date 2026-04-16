# cloudSmoker_Ver2 Functional Block Diagram

```mermaid
graph LR
    %% Power Section
    subgraph Power_System [Power Supply]
    PB[Power Bank] --> USB[USB-C]
    USB --> PM[Power Regulation]
    end

    %% Input Section
    subgraph Sensing [Analog Front-End]
    T1[Thermistor 1<br><small>Pit Probe</small>] --> ADC[Signal Conditioning / ADC]
    T2[Thermistor 2<br><small>Meat 1</small>] --> ADC
    T3[Thermistor 3<br><small>Meat 2</small>] --> ADC
    T4[Thermistor 4<br><small>Meat 3</small>] --> ADC
    end

    %% Main Logic (Central Hub)
    MCU{Microcontroller}

    %% Connections to Central Hub
    PM --> MCU
    ADC --> MCU

    %% Interaction Section (UI)
    subgraph UI_Module [User Interface]
    DIM[Display / Input Module]
    end

    %% Bidirectional UI Link
    MCU <--> DIM

    %% Styling for visual clarity
    style MCU fill:#f9f,stroke:#333,stroke-width:2px
    style PM fill:#dfd,stroke:#333
    style UI_Module fill:#e1f5fe,stroke:#01579b
    style Sensing fill:#fff4dd,stroke:#d4a017