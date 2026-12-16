# State Machine

The firmware runs a non-blocking state machine. It was carried over from cloudSmoker1 and extended for the settings menu, the cook options and probe calibration. Each pass of `loop()` runs the code for the current state, which may change it. A state draws its screen once when it is entered, not on every pass.

The state logic is in `lib/smokerStates/smokerStates.cpp`. The state names used here are the names in `smokerStates.h`. The batch calibration wizard is in `lib/calwizard/`.

This page shows how the states connect. For what each screen shows and how to use it, see [User Interface](User-Interface), [Settings Reference](Settings-Reference) and [Running a Cook](Running-a-Cook).

## How to read the diagrams

- A box is a state. The name in code font is the firmware name. The label says what is on the screen.
- Arrow labels give the input that causes the change: **Press** (a single press), **Double-Press** (two presses in quick succession), **Press Hold** (press and keep held) or **Turn** (the encoder). Timers and conditions are written in words.
- **Sleep** is an idle state with the display off, not a low-power sleep mode. Low-power sleep is not implemented because the power bank has ample capacity.

## Startup and resume

```mermaid
flowchart TD
    P(["Power-up"]) --> Q{"Stored cook?"}
    Q -->|"None, or checkpoint 12 h or older (cook closed)"| S["splashScreen"]
    Q -->|"Checkpoint under 12 h"| R["resumePrompt"]
    S -->|"Turn"| L["launchPad"]
    R -->|"Press: resume"| SR["splashScreen<br/>restored targets, 3 s"]
    R -->|"Press Hold: restart"| S
    R -->|"Double-Press"| CM["cookMenu"]
    SR -->|"3 s"| G["getTemp"]
```

On power-up the device goes to the splash screen. If a cook is stored, it goes to the resume prompt instead.

- A stored cook is resumed if its last checkpoint is less than 12 hours old. A checkpoint 12 hours or older is closed without a prompt, and the device starts at the splash screen.
- If the device starts without a clock, for example offline, it still offers the resume prompt. The time shows as unverified until SNTP sets the clock.
- **Resume prompt:** Press resumes the cook. The restored targets show on the splash for 3 seconds, then the cook starts. Press Hold ends the stored cook and starts from the defaults. Double-Press opens Cook Options. When the device is online, it also sends an ntfy alert saying it restarted during a cook.
- **Splash:** after a normal boot, or after a cook ends, turning the encoder opens the launch pad.

## Launch pad and the cook loop

```mermaid
flowchart TD
    L["launchPad"] -->|"Press: start cook"| G["getTemp<br/>read probes, run checks"]
    G --> T["txTemp<br/>send to ThingSpeak"]
    T --> SL["Sleep<br/>display off"]
    SL -->|"60 s"| G
    SL -->|"First time after start or resume"| H["Cook hint<br/>3 s"]
    H -->|"3 s"| B
    SL -->|"Turn, Press or Press Hold"| B["bbqStatus<br/>cook screen"]
    B -->|"15 s without input"| SL
    B -->|"Press Hold"| CM["cookMenu"]
```

- **launchPad:** Press starts a cook. This clears the done alerts, resets the charge count, saves the cook to flash and starts the power bank forecast. Double-Press opens Settings.
- **getTemp:** reads all four probes and runs the cook checks: meat done alerts, PIT band, probe loss, cool-down and the power bank forecast. Thresholds are on [Notifications](Notifications).
- **txTemp:** sends the readings to ThingSpeak.
- **Sleep:** the idle state between transmissions. The device reads and uploads every 60 seconds whether or not the display is on.
- **Cook hint:** the first time Sleep runs after a cook starts or resumes, "Press Hold for cook options" shows for 3 seconds.
- **bbqStatus:** the cook screen, with four pages. Turn the encoder to change page. After 15 seconds without input, the device returns to Sleep.

## Cook Options

```mermaid
flowchart TD
    CM["cookMenu<br/>Cook Options"] -->|"Keep cooking"| B["bbqStatus"]
    CM -->|"New bank"| C1["editBank<br/>capacity"]
    C1 -->|"Press"| C2["editBank<br/>charge"]
    C2 -->|"Press: restart charge count"| B
    CM -->|"End cook"| S["splashScreen"]
    CM -->|"Keep awake"| KA["keepAwakeMenu"]
    CM -->|"BLE serial"| BLE["bleMenu"]
    CM -->|"Units"| U["setTempUnits"]
    CM -->|"Meat target"| MT["meatTempMenu"]
    CM -->|"PIT target"| PT["pitTempMenu"]
    CM -->|"Press Hold"| B
```

Press Hold on any cook page opens Cook Options. Press selects an option. Press Hold returns to the cook screen, or to the resume prompt if Cook Options was opened from it.

- **New bank** asks for the new bank's capacity, then its charge. It then restarts the charge count and the forecast. Targets and done flags are kept.
- **Keep awake, BLE serial, Units, Meat target and PIT target** open the same screens as the matching Settings items. Back or Press Hold returns to Cook Options, not to Settings.
- **End cook** clears the stored cook, returns the targets to their defaults and shows the splash screen.

Settings cannot be reached while a cook is running. During a cook, the power bank is changed only through New bank.

## Settings

```mermaid
flowchart TD
    LP["launchPad"] -->|"Double-Press"| ST["changeSettings<br/>Settings"]
    ST -->|"Back"| LP
    ST -->|"Press Hold"| SP["splashScreen"]
    ST -->|"Items 1 to 10"| SUB["Item screens<br/>see table"]
    SUB -->|"Back or Press Hold"| ST
```

Settings opens from the launch pad by Double-Press. Turn the encoder to pick an item, then press to open it. Back returns to the launch pad, or to the resume prompt if Settings was opened from there. Press Hold at the top level returns to the splash screen.

| # | Menu item | States | How it works |
|:--|:--|:--|:--|
| 1 | Meat Temp Target | `meatTempMenu`, `editMeatTarget` | Lists the meat probes that are plugged in, then Back. Press a probe, turn to set its target, then press to save. Press Hold leaves without saving. A target below 145 °F shows a warning but can be saved. |
| 2 | Pit Temp Target | `pitTempMenu`, `editPitLimit` | Min, Max, Back. Press to edit, then press to save. Min can be set to Off. Min and Max must be at least 5 °F apart. |
| 3 | Units | `setTempUnits` | Toggle between °F and °C, then Back. The firmware stores temperatures in °F and converts for display. |
| 4 | Calibrate Probes | `calProbeMenu` and the calibration states | See [Probe calibration](#probe-calibration) below. |
| 5 | Rail Voltage | `railStatus` | Read only. Shows the live 5 V rail reading beside the stored value. Press Hold leaves. |
| 6 | Power Bank | `bankMenu`, `editBank` | Capacity (1,000 to 30,000 mAh, in 500 mAh steps) and Charge (10 to 100%, in 10% steps). Press to save. |
| 7 | BLE Serial | `bleMenu` | On or Off. Default is Off. The six-digit passkey is shown on this screen. |
| 8 | Connectivity | `setupPortal` | Opens the setup portal for three minutes. Submitting saves at once. Press Hold closes the portal early. |
| 9 | Check Update | `updateCheck` | Runs the check and shows the result. Refused during a cook. A staged update restarts the device. Press or Press Hold returns. |
| 10 | Keep Awake | `keepAwakeMenu` | On or Off. Default is Off. See [Background work](#background-work). |
| 11 | Back | | Returns to the launch pad, or to the resume prompt if Settings was opened from there. |

## Probe calibration

Calibration starts from Settings item 4, Calibrate Probes. Calibrate a single probe, or choose All probes to run every plugged-in probe as a batch. The procedure is on [Calibrating Probes](Calibrating-Probes). The calculation and limits are on [Probe Calibration](Probe-Calibration). This section covers the states only.

### Single probe

```mermaid
flowchart TD
    CP["calProbeMenu<br/>Calibrate Probes"] -->|"Press a probe"| ICE["calWaitIce<br/>ice point"]
    ICE -->|"Settled, then press"| BR["calWaitBoil<br/>boil reference"]
    BR -->|"Press: start capture"| BC["calWaitBoil<br/>boil point"]
    BC -->|"Settled, then press"| RES["calResult"]
    RES -->|"Press: save"| CP
    RES -->|"Press Hold: discard"| CP
    ICE -->|"2 min timeout, then press"| CP
    BC -->|"2 min timeout, then press"| CP
```

- The ice point is saved as soon as it settles, and the boil point when it settles. Press Hold at any stage returns to the menu. Points already stored are kept.
- A result is accepted only if the two points are at least 100 °F apart and the gain and offset are within limits.
- The single-probe flow checks the gain and offset limits only. The batch flow also refuses an ice point outside 28 to 36 °F and a boil point more than 5 °F from the reference.
- In the menu, Double-Press a probe to reset it to the factory curve (gain 1.0, offset 0.0) and delete its stored points. Double-Press All probes to reset all four.

### Batch (All probes)

```mermaid
flowchart TD
    CP["calProbeMenu<br/>All probes"] --> ICE["Batch ice stage"]
    ICE -->|"All settled, or press to skip"| BR["Batch boil reference<br/>185 to 215 F"]
    ICE -->|"No probe plugged in"| RV
    BR -->|"Press"| BO["Batch boil stage"]
    BO -->|"All settled, or press to skip"| RV["Review"]
    RV -->|"Press: save passing probes"| CP
    RV -->|"Press Hold: discard"| CP
```

- Press Hold at any batch stage returns to the menu.
- Unplugged probes are skipped. If no probe is plugged in, the batch goes straight to review.
- Press during the ice or boil stage ends that stage. Probes that have not settled are skipped.
- The review lists each probe's result. Press saves the probes that pass. Press Hold discards the review. Stored points are kept either way.

## Background work

These run in every state. They are not states of their own.

- **Keep Awake.** When on, the device runs a 500 ms load every 8 seconds, which stops some power banks switching off. It runs from the main loop and does not change state.
- **Cook saves.** The cook is saved to flash when it starts, when its targets or units change, and at periodic checkpoints during the cook. This is what lets the resume prompt restore it after a restart.
- **Other services.** BLE serial and the update rollback check run from the main loop. After an update, the new firmware is confirmed about two minutes after boot. See [Updates](Updates).

## Firmware state reference

| Firmware state | Screen | Notes |
|:--|:--|:--|
| `splashScreen` | Splash | Targets at boot and after End cook. Shown for 3 s after a resume. |
| `launchPad` | Launch pad | Press starts a cook. Double-Press opens Settings. |
| `resumePrompt` | Resume prompt | A stored cook was found at startup. |
| `getTemp` | None | Reads probes and runs the cook checks. |
| `txTemp` | None | Sends readings to ThingSpeak. |
| `Sleep` | Display off | Idle between transmissions. |
| `bbqStatus` | Cook screen | Four pages. |
| `cookMenu` | Cook Options | Eight options. |
| `changeSettings` | Settings | Eleven items. |
| `meatTempMenu` | Meat Temp Target list | Plugged-in meat probes, then Back. |
| `editMeatTarget` | Meat target editor | |
| `pitTempMenu` | Pit Temp Target list | Min, Max, Back. |
| `editPitLimit` | PIT limit editor | |
| `setTempUnits` | Units | Toggle, then Back. |
| `railStatus` | Rail Voltage | Read only. |
| `bankMenu` | Power Bank list | Capacity, Charge, Back. |
| `editBank` | Capacity or charge editor | Also used by New bank during a cook. |
| `bleMenu` | BLE Serial | On or Off. |
| `setupPortal` | Connectivity portal | Open for three minutes. |
| `updateCheck` | Check Update | Shows the result. |
| `keepAwakeMenu` | Keep Awake | On or Off. |
| `calProbeMenu` | Calibrate Probes | Probe list, All probes, Back. |
| `calWaitIce` | Ice point | Single probe. |
| `calWaitBoil` | Boil reference, then boil point | Single probe. |
| `calResult` | Calibration result | Single probe. |
| `calBatch` | Batch stages | Ice, boil reference, boil. |
| `calReview` | Batch review | Save or discard. |