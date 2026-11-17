# cloudSmoker2: System Overview & Process Flow

Building on the foundation of **cloudSmoker1** (ESP8266, 2 probes, 16x2 LCD, ThingSpeak + ThingTweet), **cloudSmoker2** modernises both the hardware and firmware architecture around a custom 4-layer SMD PCB, an **ESP32-C3** microcontroller, 4-channel 16-bit temperature sensing, power-bank coulomb counting, non-volatile crash recovery, and direct-to-phone push alerts.

---

## High-Level Process Flow Diagram

```mermaid
flowchart LR
    %% Inputs
    subgraph SENSORS["1. Sensors & Power"]
        PROBES["4x Temp Probes<br/>Pit & Meat 1–3"]
        PWR["USB-C Power Bank<br/>Voltage & Charge"]
    end

    %% Core Processing
    subgraph DEVICE["2. cloudSmoker2 Device"]
        ADC["16-Bit ADC &<br/>Power Monitor"]
        MCU["ESP32-C3<br/>• Steinhart-Hart & Calibration<br/>• Cook Persistence & Safety<br/>• Signed OTA Updates"]
        UI["Local UI<br/>• Round Color TFT<br/>• Rotary Encoder<br/>• BLE / USB Terminal"]
    end

    %% Cloud & Alerts
    subgraph CLOUD["3. Cloud & Alerts"]
        TS["ThingSpeak<br/>Live Dashboard & Graphs"]
        NTFY["ntfy.sh<br/>Smartphone Push Alerts"]
    end

    PROBES --> ADC
    PWR --> ADC
    ADC --> MCU
    UI <--> MCU
    MCU -- "Wi-Fi Upload<br/>(60s)" --> TS
    MCU -- "Exceptions &<br/>Done Alerts" --> NTFY
```

---
## TFT_eSPI Library Issue: SPI port mismatch and workaround

I am using the popular third party TFT_eSPI library to drive my round GC9A01 display.  

The GC9A01 display would not initialise on the cloudSmoker2 PCB, although the same display code previously worked on the DFRobot ESP32 breadboard. The serial monitor showed a panic and a core dump.  The fault was a store to address `0x10` on the first SPI command. The decoded trace placed it in `TFT_eSPI::begin_tft_write()`, reached from `TFT_eSPI::init()`.

The cause is a mismatch between two conventions. TFT_eSPI's ESP32-C3 processor header sets `SPI_PORT` to `SPI2_HOST`, which is the enum value 1 in the ESP-IDF headers. The C3 register macro `REG_SPI_BASE(i)` only returns a valid base address for the peripheral number 2, so with `SPI_PORT` set to 1 it returns 0. `SPI_USER_REG(SPI_PORT)` then evaluates to 0x10, and the first write through `*_spi_user` faults. On the classic ESP32 the same macros accept the enum, which is why the breadboard worked.

The fix tested on hardware is `#define SPI_PORT 2` in `Processors/TFT_eSPI_ESP32_C3.h`. Because `.pio/libdeps` is regenerated on library refresh, the change is applied by a pre-build script, `patch_tft_c3.py`, wired in through `extra_scripts` in the `[env:cloudsmoker2]` section. The script replaces the single `SPI_PORT` line once, marks it with a comment, and skips the change on later builds. The first attempt used a version-guarded block keyed to `ESP_ARDUINO_VERSION_MAJOR`, but the guard did not take effect in this build, so the script now sets the value unconditionally. That is correct for Arduino-ESP32 3.x, which this project uses. The script should be removed once upstream fixes the header.

The issue was reported to the TFT_eSPI project at [github.com/Bodmer/TFT_eSPI/issues/3454](https://github.com/Bodmer/TFT_eSPI/issues/3454#issuecomment-6381438145), which describes a related blank-screen symptom on C3 boards with Arduino-ESP32 3.x. Check the upstream status before removing the workaround, since a fixed release may still need to be picked up.