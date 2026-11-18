# cloudSmoker2: Firmware Systems Overview

This page shows how the firmware is divided into subsystems and how data moves between them. The cook states are on the [State Machine Structure](https://github.com/cwgstreet/cloudSmoker/wiki/V2-SM_structure) page. The hardware layout is on the [Block Diagram](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Design-Block-Diagram) page.

---

## Process Diagram

```mermaid
flowchart LR
    subgraph FIELD["Field inputs"]
        PROBES["Thermistor probes<br/>PIT, MEAT1 to MEAT3"]
        BANK["USB-C power bank"]
    end

    subgraph ACQ["Acquisition (I2C)"]
        ADS["ADS1115<br/>probe channels"]
        INA["INA226<br/>bank current and voltage"]
    end

    subgraph FW["Firmware (ESP32-C3)"]
        COND["Conditioning<br/>median filter<br/>Steinhart-Hart<br/>probe-insert check"]
        COOK["Cook logic<br/>done targets<br/>PIT band<br/>charge estimate"]
        STORE[("NVS<br/>settings, cook state,<br/>charge checkpoint")]
        UI["Interface<br/>TFT, encoder, menus<br/>USB and BLE terminal"]
        NET["Connectivity<br/>Wi-Fi, SNTP,<br/>upload scheduler"]
        UPD["Update<br/>signed manifest<br/>rollback guard"]
    end

    subgraph EXT["External services"]
        TS["ThingSpeak<br/>dashboard"]
        NTFY["ntfy.sh<br/>push alerts"]
        GH["GitHub Releases<br/>stable channel"]
        PHONE["Phone<br/>BLE serial"]
    end

    PROBES --> ADS
    BANK --> INA
    ADS --> COND
    COND --> COOK
    INA --> COOK
    COOK <--> STORE
    COOK <--> UI
    UI <--> PHONE
    COOK --> NET
    NET --> TS
    COOK --> NTFY
    NET --> UPD
    UPD <--> GH
```
## Debug Builds

The `cloudsmoker2_debug` environment extends `cloudsmoker2` and adds the debug flags below. Each flag can be individually or collectoively enabled (commented out or left in) whin the cloudsmoker2 env within `platformio.ini`. 

The production `cloudsmoker2` environment that is typically flashed `pio run -e cloudsmoker2` to a working device defines no debug capabilities  to minimise file size.

If debugging capabilities are required, flash the cloudsmoker2_debug environment: `pio run -e cloudsmoker2_debug`.   

| Flag | Effect |
|---|---|
| `DEBUG_ADC_Temps` | Prints the raw ADC table after each reading cycle |
| `DEBUG_COOK_CMDS` | Bench (serial monitor) commands for cook handling: `cookEnd`, `cookAge`, `cookShow`, `cookInfo` |
| `DEBUG_BANK_DIAG` | Bench  (serial monitor) commands for the power bank |
| `DEBUG_COOLDOWN_SHORT` | Cool-down hold limit 2 minutes instead of 2 hours.  Used to speed up bench testing and must not be used for a real cook. |
| `DEBUG_BLE_STATUS` | Displays BLE serial status line every 2 seconds: passkey, bonds, queue to serial monitor|
| `DEBUG_NVS_STATS` | Prints NVS statistics to the serial monitor |
| `DEBUG_OTA` | Prints the generated OTA password on first boot only, and only when no cook is stored |
| `ENABLE_OTA` | Enables OTA, Over the Air, flashing to  |

---

## Subsystems

**Acquisition.** The ADS1115 reads the four probe channels. Each probe is wired so the input reads ground when the probe is unplugged, which is how insertion is detected. The INA226 measures current and voltage on the USB-C input from the power bank.

**Conditioning.** Each reading passes through a median filter and then the Steinhart-Hart
----
Old version
# cloudSmoker2: System Overview & Process Flow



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