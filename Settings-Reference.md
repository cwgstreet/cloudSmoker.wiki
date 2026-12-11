# Settings Reference

This page lists the items on the device's Settings menu, in the order the device shows them. To open Settings, double-press on the launch pad. Press hold backs out one level. Menus wrap, so turning the encoder past the last item returns to the first.

Units, BLE Serial, Keep Awake, the power bank capacity and the stored connectivity details are kept between cooks. Targets and the PIT band return to their defaults at the start of each new cook. The power bank charge also returns to 100%.

| # | Menu item | Options | Default | What it does |
|:--- |:--- |:--- |:--- |:--- |
| 1 | Meat Temp Target | MEAT1, MEAT2, MEAT3, Back | 203°F | Sets the done target for each meat probe. Only probes plugged in when you open the menu are listed. The editor accepts 115 to 220°F, or 46 to 104°C. A value below 145°F shows a warning, but you can still save it. See [Targets](Running-a-Cook#targets). |
| 2 | Pit Temp Target | Min, Max, Back | Min 225°F, Max 250°F | Sets the PIT band. Min can be set to Off, which turns off the low-temperature alert. Min runs from 50°F (10°C) up to 5°F below Max. Max runs from 5°F above Min (or 50°F when Min is Off) up to 572°F (300°C). See [Targets](Running-a-Cook#targets). |
| 3 | Units | Fahrenheit, Centigrade | Fahrenheit | Sets the units for all temperatures on the device. See [Units](Running-a-Cook#units). |
| 4 | Calibrate Probes | PIT, MEAT1, MEAT2, MEAT3, All probes, Back | Not applicable | Runs calibration for one probe, or for all plugged-in probes in batch. Double-press resets a probe's calibration, and the reset asks you to confirm. See [Calibrating Probes](Calibrating-Probes). |
| 5 | Rail Voltage | Read only | Not applicable | Shows the measured 5 V rail alongside its calibrated value. Press hold to leave. Shows "no device" if the power monitor isn't found. |
| 6 | Power Bank | Capacity, Charge, Back | 10,000 mAh, 100% | Capacity sets the bank size, from 1,000 to 30,000 mAh in 500 mAh steps. Charge sets the current charge, from 10% to 100% in 10% steps. Changing either during a stored cook asks you to confirm the new bank, and the count restarts. See [Power Bank](Running-a-Cook#power-bank). |
| 7 | BLE Serial | On, Off | Off | Turns Bluetooth serial on or off. The six-digit passkey is shown on this screen. The change applies at once. See [First Setup](First-Setup#5-bluetooth-optional). |
| 8 | Connectivity | Opens the setup portal | Not applicable | Opens the setup portal for three minutes, or until you press hold. It holds the WiFi network, the ThingSpeak write key, the ThingSpeak channel ID and the ntfy topic. A blank ThingSpeak key or ntfy topic turns that feature off. See [First Setup](First-Setup#3-connect-device-to-wifi). |
| 9 | Check Update | Runs the check | Not applicable | Checks for a firmware update now. Results: Up to date, Update staged (the device restarts), Cook running (no update during a cook), No Wi-Fi, Clock not set, or Update failed. See [Updates](Updates). |
| 10 | Keep Awake | On, Off | Off | Defeats Power Bank auto-off feature triggered in some Power Banks during low / idle power consumption.  Runs a small periodic load so a power bank that auto switches off when idle stays on. Uses some battery. Alternative:  some Power Banks have a low power mode that can be enabled - consult your Power Bank manual|
| 11 | Back | Not applicable | Not applicable | Returns to the launch pad, or to the resume prompt if Settings was opened from there. |