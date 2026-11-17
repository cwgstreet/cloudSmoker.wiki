**Parking Lot - delete later**

# cloudSmoker2 Firmware To-Do (Parking Lot)

Priority order. Items 1 to 4 are the hardware-facing core. Items 5 to 7 are the power and battery track, which can run in parallel. Items 8 to 11 are connectivity and housekeeping.

## Priority

1. [X] Four thermistor channels: PIT (AIN0), MEAT1 (AIN1), MEAT2 (AIN2), MEAT3 (AIN3)
2. [X] ADC PGA gain: choose from the measured channel voltage range **Dropped - basically unnecessary**
3. [X] Probe insert detection: confirm the jack switch behaviour on hardware (raw ADC with probe in and out)
4. [X] SteinhartHart: per-probe coefficient modifiers from calibration
5. [X] INA226 driver: live readout of current and bus voltage
6. [X] Settings and persistence (NVS): nominal capacity, correction factor, start charge, coulomb-count checkpoints
7. [x] Coulomb counting: state of charge with a 5 V capacity correction from a measured full discharge
8. [X] Test WiFiManager (portal, saved credentials, offline fallback)
9. [X] Partition table review and flash reduction (app image currently about 72% of the 1.3 MB partition)
10. [ ] OTA firmware updates (depends on item 9)
11. [X] Back end stack review, then ThingSpeak replacement decision (later)
12. [ ] Bench Verify ADC firmware fixes: Tie AIN0 to GND and AIN1 to a known voltage, such as 3.3 V through a divider. Then read the two channels alternately, printing each raw value, with the old code and then the new one. With the old code, the first value after each switch should show the other channel’s voltage. With the new code, every value should match its own channel.
13. [x] Notifications via nfty?
14. [X] Exceptions:  no probe, Meat Done, potentially food poisoning range risk flags?
15. [X] Write small ESP32-C3 firmware routine to map incoming and outgoing hardware serial data to a BLE characteristic; want to be able to field debug device using iPhone 16 Pro and 
16, [X] Encrypt Flash  - **Risk Assessed - unnecessary**
17  [X]  Move key / passcode / password entry to Wifi manager and depreciate secrets.h  status **mostly done but debugging BLE serial term** 
18  [X] Update ThingSpeak dashboard

## Housekeeping

- [ ] Review the breadboard `USE_ADS1015` code path, now the only remaining ADS1015 reference
- [ ] Silence the TOUCH_CS warning with `-D TOUCH_CS=-1`, if the build noise is unwanted
- [ ] Fix the `[env:native]` section so it doesn't inherit the Arduino framework and ESP32 libraries (before unit tests)
- [ ] Unit tests: start once pure-logic functions exist (SteinhartHart, state machine, capacity maths)

## Future - defer now
- [ ] Check TFT_eSPI issue #3454 and the upstream C3 fix. Remove `patch_tft_c3.py` and its `extra_scripts` line once a fixed release is in use
- [ ] Revisit the display library choice (LovyanGFX) only if TFT_eSPI stays inactive

## Cosmetic
- [ ] clean up Settings menu;

## enclosure- FreeCad & 3D Printing
1.  [ ] fix magnets - overcome shear.  More magnets or change friction with rubber
2.  [ ] add case set screw to hold snap fit top and bottom together if device dropped
3.  [ ] Look at logo - missing grill top
4.  [ ] Rename jacks P, M1, M2 and M3
5.  [ ] print jack plug sleeves
5.  [ ] print probe spool holders

## More
These are worth considering when finalising the diagrams and the underlying code documentation:

   1. [ ] **`resumePrompt` is declared but not currently reached.** It has a `case` implementation in `smokerStates.cpp`, but the supplied source contains no assignment to `smokerState = resumePrompt`. It is therefore omitted from the operational diagrams. The current boot-resume path uses `splashScreen` and `resumeSplashEndMs`.
   2. [ ] **`Sleep` is capitalised in the enum.** The diagrams retain the code's state names.
   3. [ ] **`default` fallback:** An unrecognised state falls back to `bbqStatus`.
   4. [ ] **Not every UI screen is a state.** For example, the four BBQ display pages are handled inside `bbqStatus`; the individual settings menu entries are represented by separate states only where the code actually transitions to them.
   5. [ ] **Background activities are not separate states.** The INA226 charge update, BLE serial pump, cook checkpoint and serial calibration commands are serviced from the main `loop()` alongside `processState()`.


## cloudSmoker1

1. [ ] update cs1 code to include ThingSpeak rotated key and reflash firmware to old device -> otherwise will not work!
2. [ ] fix degC settings entry bug

## Done

- [x] PCB display working (SPI_PORT workaround via pre-build script)
- [x] Display rotation set to 180 degrees
- [x] Pin defines renamed to schematic net names (both environments)
- [x] Debug printf and AI debug comment removed from lcd.cpp
- [x] ADS1115 object renamed to `ads1115`; both environments compile
- [x] CWG_ADS1115 constructor passes address and wire through to base class
- [x] Supply-voltage ADC measurement dropped (obsolete from ver1)

--------
## Other

Because USB provides excellent software visibility:

Consider adding *firmware test modes for analog debugging*.

Example:

* freeze SPI updates
* disable PWM
* sequential ADC capture
* quiet-mode acquisition

This can help isolate:

* digital coupling
* PWM contamination
* USB noise

far more effectively than hardware changes alone.  **Create debug library with functions to do this at start up?**



