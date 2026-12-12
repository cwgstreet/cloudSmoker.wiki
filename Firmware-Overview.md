# Firmware Overview

This page summarises the device firmware and how data moves between its parts.

The firmware is built around a state machine, summarised on the [State Machine](State-Machine) page. The hardware layout is on the [Block Diagram](Block-Diagram) page, and the serial commands are on the [Serial Commands](Serial-Commands) page.

The firmware builds with PlatformIO on Arduino-ESP32 2.0.17 (ESP-IDF 4.4.7). The framework is pinned to `espressif32@6.8.0` in `platformio.ini`.

---

## Features

* **Cook monitoring**
    * **On-device display:** the round colour screen shows the active probes, and the rotary encoder moves between pages. Unplugged probes show NO DATA and are left out of alerts. The cook screen also shows the power bank's remaining charge as a percentage.
    * **Cloud dashboard:** logs to a user-configured [ThingSpeak](https://thingspeak.mathworks.com/) channel every 60 seconds. See [ThingSpeak Dashboard](ThingSpeak-Dashboard).
    * **Time synchronisation:** the clock is set over SNTP once Wi-Fi connects. A cook resumed offline shows "time unverified" until then.

* **Cook control**
    * **Ending a cook:** press hold on the cook screen to open Cook Options, then select `End cook`. This clears the stored cook and returns the device to the splash screen.
    * **Resuming after a restart:** if the last checkpoint is less than 12 hours old, the device shows the resume prompt. Press resumes the cook, press hold restarts it from the defaults, and double press opens Cook Options. Otherwise the device goes to the launch pad, where you can start a new cook or change settings.

* **Power bank battery management**
    * **Remaining charge estimate:** tracks the charge drawn at 5 V, starting from the bank capacity and starting charge you enter.
    * **Charge forecast:** warns once per cook if the bank looks too short for a 14-hour cook. The estimate uses the draw averaged over the last 30 minutes. The forecast is re-armed when a new bank is fitted.
    * **Bank swapping:** from Cook Options during a cook, select `New bank`. The device asks for the new bank's capacity and current charge, restarts the charge count and re-arms the forecast. Targets and done flags are kept, so the cook carries on.

* **Push notifications:** alerts go to the user's phone through [ntfy.sh](https://ntfy.sh). There are eight alert types: PIT out of band, meat done, cooling warning, cooling danger, discard reminder, probe lost, power bank, and restart during cook. The [Notifications](Notifications) page has the table and the delivery details. [Running a Cook](Running-a-Cook#alerts) explains when each one fires during a cook.

* **Device setup**
    * **Settings menu:** adjusts the PIT band, the meat done targets, units, probe calibration, Rail Voltage, the power bank, BLE Serial, Connectivity, Check Update and Keep Awake. See [Settings Reference](Settings-Reference).
    * **Stored credentials:** the Wi-Fi network, ThingSpeak write key, ThingSpeak channel ID and ntfy topic are entered through the setup portal and stored on the device.

* **Serial monitor and BLE terminal**
    * **BLE serial terminal:** turned on or off in Settings, and off by default on new devices. When on, a paired phone running a serial terminal app such as BLE Serial can send the same commands as USB.
    * **Command confirmation:** calibration and charge commands that affect readings or the battery estimate need a typed `yes` before they apply. `cal`, `calReset`, `railV` and `chargeReset` all do this. If `yes` isn't typed within 30 seconds, the change is cancelled and nothing is altered.

* **Firmware updates**
    * **Checks:** at start-up when no cook is stored, and when Check Update is chosen in Settings. See [Updates](Updates).
    * **Signed releases:** each update is signature-checked before it is installed, so tampered firmware is refused.
    * **Rollback:** if the new firmware doesn't finish starting up within two minutes, the device returns to the previous version.
    * **Cook safety:** updates never install while a cook is stored.

---

## Process diagram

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

**Acquisition.** The ADS1115 reads the four probe channels. Each probe jack is wired so the input reads ground when no probe is plugged in, which is how insertion is detected. The INA226 measures current and voltage on the USB-C input from the power bank.

**Conditioning.** Each reading passes through a median filter, then the Steinhart-Hart conversion, using per-probe coefficients from calibration. An unplugged probe reports NO DATA and is left out of alerts.

**Cook logic.** Each meat probe has its own done target and produces one done alert per cook. The alert doesn't repeat when the probe cools and reheats. PIT has a min and a max, and an excursion only alerts after it has lasted 5 minutes, so lid openings don't trigger it. Min can be set to Off, which disables the low-temperature alert.

The charge estimate is the bank's rated capacity × 0.74 × charge %, less the charge drawn since the cook started. Banks are rated at the battery's nominal voltage, about 3.7 V. The 0.74 factor converts that rating to the usable energy at the 5 V output. The estimate runs once per 60-second cycle, so a done alert can arrive up to one cycle after the probe reaches its target.

**Persistence.** Settings, targets, done flags, the cook-active flag, the charge count and the last checkpoint time are stored in NVS. The charge count is checkpointed every 5 minutes if it has moved by at least 1 mAh, and also on reset and at cook end. Targets are written at cook start and on change, not at every checkpoint.

On boot, a stored cook with a checkpoint less than 12 hours old offers the resume prompt. A checkpoint 12 hours or older closes the cook quietly, and the targets and charge return to their defaults. If the device boots offline with a cook stored, it resumes and shows "time unverified" until the clock is set from the network.

**Interface.** The display, encoder and menus drive the device locally. The cook screen steps through the probe pages with the encoder. USB serial and BLE serial use the same command handler. BLE pairing uses a six-digit code, created on first boot and kept in NVS. The code is shown on the BLE settings screen and by the `passkey` command. Commands are accepted over BLE only on an encrypted, bonded link. The BLE setting is saved, and new devices start with BLE off.

**Connectivity.** Wi-Fi is set up through WiFiManager, and SNTP sets the clock once the connection is up. The ThingSpeak upload runs every 60 seconds to one channel. Alerts are sent to ntfy.

**Update.** The device checks for an update at start-up when no cook is stored, and when Check Update is chosen in Settings. There is no daily check. The manifest is signed with ECDSA P-256, and the signature is checked over the raw bytes before anything is parsed. The manifest version must be newer than the version compiled in. The image is hashed as it streams, and it is committed only if the hash matches the signed manifest. After the reboot into the new image, the rollback guard keeps the image only if its health checks pass within two minutes. Downloads are accepted only from the project's GitHub release path, and the TLS chain is pinned to two roots. See [Pull-Update Design](Pull-Update-Design) for the full design.

---

## Debug builds

Debug commands and features are controlled by build flags in the `cloudsmoker2_debug` environment in `platformio.ini`. Each flag can be commented out on its own. The production `cloudsmoker2` environment defines none of them.

For a real cook, flash `cloudsmoker2`. The `DEBUG_COOLDOWN_SHORT` flag shortens the cool-down hold to 2 minutes, and must not be used for a real cook.

| Flag | Effect |
|:--- |:--- |
| `DEBUG_ADC_Temps` | Prints the raw ADC table after each reading cycle |
| `DEBUG_COOK_CMDS` | Bench commands: `cookEnd`, `cookAge`, `updatetest`, `updatecommit`, `updateinstall` |
| `DEBUG_BANK_DIAG` | Bench commands for the power bank |
| `DEBUG_COOLDOWN_SHORT` | Cool-down hold 2 minutes instead of 2 hours |
| `DEBUG_BLE_STATUS` | BLE serial status line every 2 seconds: passkey, bonds, queue |
| `DEBUG_NVS_STATS` | NVS statistics to the serial monitor |
| `DEBUG_OTA` | Prints the OTA password when it is created, and enables the `otapw` command |
| `ENABLE_OTA` | Compiles in the ArduinoOTA upload service |

The production commands, including `cookShow` and `cookInfo`, are on the [Serial Commands](Serial-Commands) page.

---

## OTA upload

The ArduinoOTA upload service is compiled only into builds with `ENABLE_OTA`: `cloudsmoker2_debug` and `cloudsmoker2_ota`. The production build doesn't include it. The service starts only when no cook is stored.

The device creates its OTA password the first time it needs one, and stores it in NVS. It prints the password to the serial monitor only when it's created, and only in a build with `DEBUG_OTA`. The `otapw` command prints the stored value over USB, and its reply never goes to the BLE link.

The uploader needs the same password. Keep it in a file outside the repository, for example `~/.config/cloudsmoker/ota_password`, with permissions 600. Set `OTA_PASSWORD` for each upload only, so it isn't left in the shell:

```
OTA_PASSWORD="$(cat ~/.config/cloudsmoker/ota_password)" pio run -e cloudsmoker2_ota -t upload
```

The `cloudsmoker2_ota` environment passes the value to `espota` with `--auth`. Set `upload_port` in `platformio.ini` to the device's IP address before you upload.

Boards built before the first official release are updated by USB flash. Released boards update over the air from the stable channel. See [Updates](Updates) and [Pull-Update Design](Pull-Update-Design).

---

## Known issue: TFT_eSPI SPI port mismatch

The project uses the third-party TFT_eSPI library to drive the round GC9A01 display.

The display wouldn't initialise on the cloudSmoker2 PCB, although the same code had worked on the DFRobot ESP32 breadboard. The serial monitor showed a panic. The fault was a store to address `0x10` on the first SPI command, in `TFT_eSPI::begin_tft_write()`, reached from `TFT_eSPI::init()`.

The cause is a mismatch between two conventions. TFT_eSPI's ESP32-C3 processor header sets `SPI_PORT` to `SPI2_HOST`, which is the enum value 1 in the