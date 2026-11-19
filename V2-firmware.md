# cloudSmoker2 Firmware Systems

This page summarises the device firmware and how data moves between them. 

A state machine approach is at the core of the cloudSmoker2 firmware summarised at [State Machine Structure](https://github.com/cwgstreet/cloudSmoker/wiki/V2-SM_structure) page. The hardware layout is on the [Block Diagram](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Design-Block-Diagram) page. The serial commands are on the [Serial Commands](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Serial-Commands) page.

The firmware builds with PlatformIO on Arduino-ESP32 2.0.17 (ESP-IDF 4.4.7). The framework is pinned to `espressif32@6.8.0` in `platformio.ini`.

---

## What the Finished Device Does

*  **Cook monitoring**
    - **On-Device Display:** the round colour screen shows the active probes, and the rotary encoder moves between pages. Unplugged probes show NO DATA and are left out of alarms. The cook screen also shows the power bank's remaining charge as a percentage.
   - **Cloud dashboard:** logs to a user-configured [ThingSpeak](https://thingspeak.mathworks.com/) channel every 60 seconds, providing a live web-based graphical dashboard.
   - **Automatic time synchronisation:** clock is set over SNTP once Wi-Fi connects, and a cook resumed offline shows “time unverified” until then.
   

*  **Cook control**
      - **Ending a cook:** from the cook options menu, select `End cook` and tap. A long hold press will also take you to the `End cook` screen.  This clears the stored cook and returns the device to setup.
      - **Resuming after a reset or power interruption:** if the last checkpoint is less than 12 hours old, the device asks whether to resume or start a new cook.  Otherwise it takes you to `Launch Pad` where you can start a new cook or enter/change device settings.

*  **Power bank battery management**
    - **Remaining Charge estimate:** tracks the charge drawn at 5V, starting from user-provided bank capacity and starting charge percentage.
    - **Power Bank Charge Forecast:** warns once per cook if the bank looks too short for a 14 hour cook. The estimate uses the draw averaged over the last 30 minutes, and the warning is re-armed when a new bank is fitted.
    - **Power Bank Swapping:** facilitates Power Bank replacement.  From the cook options menu during cook, select `New bank` and tap. The device asks for the replacement bank's capacity and its current charge, then restarts the charge count, and re-arms the forecast. Targets and done flags are kept, so the cook carries on.

*  **Push Notifications:** Notifications go to the user's mobile device(s) through [ntfy.sh](https://ntfy.sh). There are four kinds:
    1)  **PIT excursion:** PIT temperature has stayed outside its min and max for 5 minutes.
    2)  **Done:** a meat probe has reached its target temperature. Each probe alerts once per cook, and does not alert again if it cools and reheats.
    3)  **Cool-down Safety Monitoring:** after a done probe has been above 150 °F, the device warns at 150 °F. At 140 °F it sends a food safety danger alert with the elapsed and remaining minutes. If the probe stays below 140 °F for two hours, it sends a recommended discard alert.
    4) **Power Bank Charge Forecast:** the once-per-cook warning described above.

*  **Device Setup**
    - **Settings menu:** adjusts PIT min and max, meat done targets for each probe, units, [probe calibration](https://github.com/cwgstreet/cloudSmoker/wiki/Calibration), and power bank capacity and starting charge.
    - **Secure credentials:** Wi-Fi, the ThingSpeak key and the ntfy topic are entered through the setup portal and stored on the device.

*  **Serial Monitor Troubleshooting**
    - **BLE serial terminal:** can be turned on or off in Settings, and is off by default on new devices. When on, it allows pairing with a mobile device (eg phone or tablet) serial terminal app such as BLE Serial for field troubleshooting.
    - **Change command confirmation:** calibration and charge commands that affect readings or the battery estimate need a typed `yes` before they apply. `cal`, `calReset`, `railV` and `chargeReset` all do this. If `yes` isn't typed within 30 seconds, the change is cancelled and nothing is altered.

*  **Firmware updates**
    - **Automatic or user-driven:** checks the official cloudSmoker GitHub repository for published, signed releases at boot, and when Check Update is chosen in Settings.
    - **Update safety:** each update is signature-checked before install, to block tampered firmware. If the new firmware fails its health checks, the device rolls back to the previous version.
    - **Safe timing:** never updates while a cook is stored.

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

---

## Subsystems

**Acquisition.** The ADS1115 reads the four probe channels. Each probe is wired so the input reads ground when the probe is unplugged, which is how insertion is detected. The INA226 measures current and voltage on the USB-C input from the power bank.

**Conditioning.** Each reading passes through a median filter and then the Steinhart-Hart temperature conversion, using per-probe coefficients from calibration. An unplugged probe reports NO DATA and is left out of alarms.

**Cook logic.** Each meat probe has its own done target and produces one done alert per cook. The alert does not repeat when the probe cools and reheats. PIT has a min and a max. An out-of-range excursion only alerts after it has lasted 5 minutes, so lid openings don't trigger it. Min can be set to Off, which disables the low-temperature alert (but facilitates cold smoking for you enthusiasts). Power Bank capacity commonly commercially marketed at nominal (lithium) voltage rather than the actual 5V output capacity.  Therefore, the charge estimate is nominal capacity × 0.74 × charge %, less the charge drawn since the cook started. This runs once per 60 s cycle, so a done alert can arrive up to one cycle (one minute) after the probe reaches its target.

**Persistence.** Settings, targets, done flags, the cook-active flag, the charge count and the last checkpoint time are stored in NVS. The charge count is checkpointed every 5 minutes if it has moved by at least 1 mAh, and also on reset and at cook end. Targets are written at cook start and on change, not at every checkpoint.

On boot, a stored cook with a checkpoint less than 12 hours old offers a resume prompt: a tap resumes the cook, and a hold press starts a new one. A checkpoint 12 hours or older closes the cook quietly, and the targets and charge return to their defaults. If the device boots offline with a cook stored, it resumes and shows "time unverified" until the clock is set via wifi.

**Interface.** The TFT, rotary encoder and menus drive the device locally. The cook screen steps through probe pages with the encoder. USB serial and BLE serial use the same command handler. BLE pairing uses a six-digit code, created on first boot and kept in NVS. It is shown on the BLE settings screen and by the `passkey` command. Commands are accepted over BLE only on an encrypted, bonded link. BLE can be turned on or off in Settings. The saved setting persists, and new devices start with BLE off.

**Connectivity.** Wi-Fi is set up through WiFiManager, and SNTP sets the clock once the connection is up. The ThingSpeak upload runs every 60 seconds to one channel. PIT excursions and done alerts go out through ntfy.

**Update.** The device checks for an update at boot when no cook is stored, and when Check Update is chosen in Settings. There is no daily check. The check is skipped while a cook is stored. The manifest is signed with ECDSA P-256, and the signature is checked over the raw bytes before anything is parsed. The version in the manifest must be newer than the one compiled in. The image is hashed while it streams, and it is committed only if the hash matches the signed manifest. After a reboot into the new image, the rollback guard keeps it only if the health checks pass within 120 seconds. Downloads are accepted only from the project's GitHub release path, and the TLS chain is pinned to two roots.

---

## Debug Builds

Debug commands and features are gated by compile-time flags in the `cloudsmoker2_debug` environment in `platformio.ini`. Each flag can be commented out on its own. The production `cloudsmoker2` environment defines none of them.

For a real cook, flash `cloudsmoker2`. `DEBUG_COOLDOWN_SHORT` shortens the cool-down hold to 2 minutes and must not be used for a real cook.

| Flag | Effect |
|---|---|
| `DEBUG_ADC_Temps` | Prints the raw ADC table after each reading cycle |
| `DEBUG_COOK_CMDS` | Bench commands: `cookEnd`, `cookAge`, `updatetest`, `updatecommit`, `updateinstall` |
| `DEBUG_BANK_DIAG` | Bench commands for the power bank |
| `DEBUG_COOLDOWN_SHORT` | Cool-down hold 2 minutes instead of 2 hours |
| `DEBUG_BLE_STATUS` | BLE serial status line every 2 seconds: passkey, bonds, queue |
| `DEBUG_NVS_STATS` | NVS statistics to the serial monitor |
| `DEBUG_OTA` | Prints the OTA password when it is created; enables the `otapw` command |
| `ENABLE_OTA` | Compiles in the ArduinoOTA upload service |

The production commands, including `cookShow` and `cookInfo`, are listed on the [Serial Commands](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Serial-Commands) page.

---

## OTA Upload

The ArduinoOTA upload service is compiled only into builds with `ENABLE_OTA`: `cloudsmoker2_debug` and `cloudsmoker2_ota`. The production build does not include it. The service starts only when no cook is stored.

The device creates its OTA password the first time it needs one, and stores it in NVS. The password is 12 characters, using lowercase letters and digits with look-alikes removed. It is printed to the serial monitor only when it is created, and only in a build with `DEBUG_OTA`. The `otapw` command prints the stored value over USB, and its reply never goes to the BLE link.

The uploader needs the same password. Keep it in a file outside the repository, for example `~/.config/cloudsmoker/ota_password`, with permissions 600. Set `OTA_PASSWORD` for each upload only, so it isn't left in the shell:

```
OTA_PASSWORD="$(cat ~/.config/cloudsmoker/ota_password)" pio run -e cloudsmoker2_ota -t upload
```

The `cloudsmoker2_ota` environment passes the value to `espota` with `--auth`. Set `upload_port` in `platformio.ini` to the device's IP address before uploading.

Until the first official release, production boards are updated by USB flash. The signed pull-update, described on [OTA Firmware Updates](https://github.com/cwgstreet/cloudSmoker/wiki/V2-OTA), is the route for released boards.

---

## Known Issue: TFT_eSPI SPI Port Mismatch

The project uses the third-party TFT_eSPI library to drive a round GC9A01 display.

The display would not initialise on the cloudSmoker2 PCB, although the same code had worked on the DFRobot ESP32 breadboard. The serial monitor showed a panic and a core dump. The fault was a store to address `0x10` on the first SPI command. The decoded trace placed it in `TFT_eSPI::begin_tft_write()`, reached from `TFT_eSPI::init()`.

The cause is a mismatch between two conventions. TFT_eSPI's ESP32-C3 processor header sets `SPI_PORT` to `SPI2_HOST`, which is the enum value 1 in the ESP-IDF headers. The C3 register macro `REG_SPI_BASE(i)` only returns a valid base address for peripheral number 2. With `SPI_PORT` set to 1 it returns 0, so `SPI_USER_REG(SPI_PORT)` evaluates to 0x10, and the first write through `*_spi_user` faults. On the classic ESP32 the same macros accept the enum, which is why the breadboard worked.

The fix tested on hardware is `#define SPI_PORT 2` in `Processors/TFT_eSPI_ESP32_C3.h`. Because `.pio/libdeps` is regenerated on library refresh, the change is applied by a pre-build script, `patch_tft_c3.py`, wired in through `extra_scripts` in the `[env:cloudsmoker2]` section. The script replaces the single `SPI_PORT` line once, marks it with a comment, and skips the change on later builds. A first attempt used a version-guarded block keyed to `ESP_ARDUINO_VERSION_MAJOR`, but the guard did not take effect in this build. The script now sets the value unconditionally, which is correct for Arduino-ESP32 2.0.17. The script should be removed once upstream fixes the header.

The issue was reported to the TFT_eSPI project at [github.com/Bodmer/TFT_eSPI/issues/3454](https://github.com/Bodmer/TFT_eSPI/issues/3454#issuecomment-6381438145). That report describes a related blank-screen symptom on C3 boards with Arduino-ESP32 3.x, which this project does not use. Check the upstream status before removing the workaround, since a fixed release may still need to be picked up.

---

## Related Pages

- [State Machine Structure](https://github.com/cwgstreet/cloudSmoker/wiki/V2-SM_structure)
- [Serial Commands](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Serial-Commands)
- [Notifications](https://github.com/cwgstreet/cloudSmoker/wiki/V2-firmaware_notifications)
- [OTA Firmware Updates](https://github.com/cwgstreet/cloudSmoker/wiki/V2-OTA)
- [Power Bank State of Charge Monitoring](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Power_Bank_SOC)
- [Probe Calibration](https://github.com/cwgstreet/cloudSmoker/wiki/Calibration)