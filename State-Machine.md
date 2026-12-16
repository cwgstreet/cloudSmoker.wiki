# cloudSmoker2 State Machine Structure

Similar to the original cloudSmokeer1, much of the cloudSmoker2 firmware is built upon a non-blocking state machine structure.  however, cloudSmoker2 expands this considerably, particularly with an extensive device settings and configuration menu and a probe calibration "wizard".

The purpose of this section is to overview the cloudSmoker2 state machine structure implemented in the firmware through State Machine Diagrams. They are split into three hierarchical views so that the main operating cycle remains readable while the expanded configuration and calibration workflows can be shown in more detail.

| Diagram | Purpose | Detail |
|---|---|---|
| 1. Main operating states | Overall device operation | Boot, splash, launch pad, cooking, temperature acquisition, transmission and sleep^ |
| 2. Settings and configuration | Setup menu and its submenus | All configuration options, navigation and return paths |
| 3. Probe calibration | Calibration workflow | Probe selection, ice-point capture, boiling-point capture, calculation and saving |

^_Sleep is a placeholder term for idle as "true" low power sleep modes have not been implemented due to excess battery capacity._

## Diagram 1 – Main operating states

```mermaid
flowchart TD
    P([Power-up]) --> S[splashScreen]
    S -->|Resume splash timer expires| G[getTemp]
    S -->|Encoder moved| L[launchPad]

    L -->|Single tap: start cook| G
    L -->|Double tap: setup| C[changeSettings]

    G -->|Read four probes; calculate temperatures; check alerts and power bank| T[txTemp]
    T -->|Transmit ThingSpeak data| SL[Sleep]

    SL -->|Transmit interval elapsed| G
    SL -->|Encoder movement or any button press| B[bbqStatus]

    B -->|Display timeout| SL
    B -->|Hold: cook options| CM[cookMenu]

    CM -->|End cook| S
    CM -->|New bank| EB[editBank]
    EB -->|Capacity saved; then charge saved| B
    CM -->|Cancel or Hold| B

    C -->|Hold: return to splash| S
```

### Main-state notes

- **splashScreen:** Displays the saved setpoints for Meat1 probe (only) and Pit min/max. Following a normal boot, encoder movement opens the launch pad. After a cook is restored, the splash screen is shown briefly before temperature acquisition resumes.
- **launchPad:** A single press starts a new cook; a double press opens settings.
- **getTemp:** Reads PIT and MEAT1–MEAT3, calculates temperatures and performs the cook monitoring checks.
- **txTemp:** Transmits the current data to ThingSpeak.
- **Sleep:** Blanks the display between transmissions. Temperature acquisition continues at the configured transmission interval.
- **bbqStatus:** Provides four display pages. A Hold opens the cook menu; the display timeout returns to Sleep.  _Sleep is a placeholder term for idle as "true" low power sleep modes have not been implemented due to excess battery capacity._
- **cookMenu:** Provides End cook, New (power) bank and Cancel. New bank allows a fresh battery Power Bank to be swapped in and runs the capacity and charge editors before returning to the cook display.

The `getTemp → txTemp → Sleep` sequence is automatic. It is not driven by encoder or button input.  Temperatures are polled and sent to the cloud every 60 seconds.

## Diagram 2 – Settings and configuration

Settings has been greatly expanded in cloudSmoker2.

The settings menu is entered from the launch pad using a double press. It contains eleven selectable entries, including Back. The encoder scrolls through the menu; a single press selects an item. A Hold from the main settings menu returns to the splash screen.


```mermaid
flowchart TD
    L[launchPad] -->|Double tap| M[changeSettings]
    M -->|10: Back| L
    M -->|Hold| S[splashScreen]

    %% Left Column: Menus with sub-states
    M -->|1: Meat temp| MM[meatTempMenu]
    MM -->|Select present<br/>meat probe| EMT[editMeatTarget]
    MM -->|Back or Hold| M
    EMT -->|Save or Hold| MM

    M -->|2: Pit temp| PM[pitTempMenu]
    PM -->|Select PIT<br/>Min or Max| EPL[editPitLimit]
    PM -->|Back or Hold| M
    EPL -->|Save or Hold| PM

    M -->|4: Calibration| CAL[calProbeMenu]
    CAL -->|Select probe| ICE[calWaitIce]
    CAL -->|Back or Hold| M
    CAL -->|Double press probe:<br/>reset calibration| CAL

    M -->|6: Power bank| BM[bankMenu]
    BM -->|Capacity<br/>or Charge| EB[editBank]
    BM -->|Back or Hold| M
    EB -->|Save or Hold| BM

    %% Right Column: Direct screens & actions
    M -->|3: Temp units| U[setTempUnits]
    U -->|Toggle units| U
    U -->|Back or Hold| M

    M -->|5: Rail status| R[railStatus]
    R -->|Hold| M

    M -->|7: BLE| BLE[bleMenu]
    BLE -->|Select On/Off<br/>or Hold| M

    M -->|8: Connectivity<br/>setup| PORT[setupPortal]
    PORT -->|Submit, timeout,<br/>or Hold| M

    M -->|9: Check update| UP[updateCheck]
    UP -->|Result: tap<br/>or Hold| M
    UP -->|Update staged| RESTART([ESP restart])

    %% Force vertical stacking in 2 columns
    MM ~~~ PM ~~~ CAL ~~~ BM
    U ~~~ R ~~~ BLE ~~~ PORT ~~~ UP
```




### Settings menu contents

| Menu entry | State(s) | Function |
|---|---|---|
| Meat temperature | `meatTempMenu`, `editMeatTarget` | Select a present meat probe and edit its done-temperature target.  Targets cannot be added to unplugged probes.|
| Pit temperature | `pitTempMenu`, `editPitLimit` | Edit PIT minimum or maximum temperature |
| Units | `setTempUnits` | Toggle between °F and °C.  Note program internally runs in °F and converts to °C for output if °C units selected|
| Calibration | `calProbeMenu` and calibration states | Wizard to calibrate and NVS store individual probe calibration coefficients; double press resets its calibration |
| Rail status | `railStatus` | Display live INA226 measured rail voltage and stored calibration rail voltage.  Measured INA226 5V rail voltage has precedence for Steinhart-Hart temperature measurements. |
| Power bank | `bankMenu`, `editBank` | Set power bank battery capacity and starting charge; critical for accurate Power Bank remaining charge monitoring. |
| BLE | `bleMenu` | Enable or disable BLE serial; default is BLE disabled for power savings.  Note BLE is only used debugging purposes to allow connection to mobile device through BLE Serial app |
| Connectivity | `setupPortal` | Open the Wi-FiManager setup portal for capture / edit of Wi-Fi SSD / Password, ThingSpeak key and ntfy topic.  Stored in persistent NVS |
| Check update | `updateCheck` | Check for firmware update and display the result |
| Back | — | Return to launchPad |

### Important navigation details

- The meat-temperature menu is built dynamically from the available meat probes, followed by Back.  Unplugged probes will not register in the menu.
- The PIT menu contains Min, Max and Back.
- The power-bank menu contains Capacity, Charge and Back.
- The BLE menu selects On or Off and then returns directly to the main settings menu.
- The connectivity portal runs for up to three minutes. A Hold closes it early. Submitted values are saved when submitted.
- The update check returns to settings after the result is displayed. If an update is staged, the ESP restarts instead.

## Diagram 3 – Probe calibration workflow

Temperature Probe Calibration is sufficiently involved to deserve its own diagram. It is a sequential workflow with cancellation paths, timeouts and a final save decision.  Details on the calibration procedure can be found [here](https://github.com/cwgstreet/cloudSmoker/wiki/Probe-Calibration).

```mermaid
flowchart TD
    M[changeSettings] -->|Select Calibration| PM[calProbeMenu]

    PM -->|Select PIT / MEAT1 / MEAT2 / MEAT3| ICE[calWaitIce]
    PM -->|Double press selected probe| RESET[Reset probe calibration to identity]
    RESET --> PM
    PM -->|Back or Hold| M

    ICE -->|Sample every second; wait for stable 10-reading window| IC[Ice point captured]
    ICE -->|Probe missing / unstable until timeout| IT[Ice timeout]
    ICE -->|Hold: cancel| PM
    IT -->|Single tap| PM

    IC -->|Single tap| BOIL[calWaitBoil]
    BOIL -->|Set boiling reference using encoder| REF[Boiling reference selected]
    REF -->|Single tap: start capture| BC[Capture boiling point]
    BOIL -->|Hold: cancel| PM

    BC -->|Stable 10-reading window| BR[Boil point captured]
    BC -->|Timeout| BT[Boil timeout]
    BT -->|Single tap| PM
    BR -->|Single tap| RESULT[calResult]

    RESULT -->|Calculate gain and offset| CHECK{Valid readings and coefficients?}
    CHECK -->|Valid| SAVE[Single tap: save calibration]
    CHECK -->|Invalid / outside limits| REJECT[Display rejection]
    SAVE --> PM
    REJECT -->|Hold: return| PM
    RESULT -->|Hold: cancel without saving| PM
```

### Calibration workflow notes

1. Select PIT, MEAT1, MEAT2 or MEAT3.
2. The ice-point stage samples once per second. It captures the average of ten readings when their spread is less than 0.5 °F.
3. The boiling-point stage allows the user to set the local boiling reference temperature with the encoder, then captures a stable ten-reading window using the same settling criterion.
4. The result stage calculates the linear gain and offset from the two measured points.
5. A valid result can be saved with a single tap. Hold cancels without saving.
6. A double press on a probe in the probe-selection menu resets that probe's calibration to identity (gain 1, offset 0).

A Hold cancels the calibration workflow at each capture/result stage. The ice and boiling capture stages also have timeout returns.

Full temperature probe calibration procedure [here](https://github.com/cwgstreet/cloudSmoker/wiki/Probe-Calibration).



