# Safety and Probes

cloudSmoker2 is designed for Maverick ET-732 and ET-733 probes, or clones that match the same electrical specification. The device can't tell a correct probe from an incorrect one. A probe with the wrong resistance still gives readings, and those readings look plausible but are wrong. Check the probe before you cook.

## Probe specification

Each probe must be a 1 MΩ NTC thermistor at 25 °C. The bias resistor and the calibration both assume this value. Probes of other values, such as 10 kΩ or 100 kΩ, will read incorrectly.  

The jacks accept an 11 mm plug. Maverick probes have a longer 15 mm plug, which can stop the tip seating fully and cause connection or insert-detection errors. Fit the plug stop described in the Probes section of [Assembly](Assembly) before you use a Maverick probe.

## Temperature ratings

The Maverick ET-731 and ET-732 cables are rated to 300 °C. Clone probes have no confirmed maximum temperature, so don't assume one. Keep probe cables clear of the firebox and direct flame, and keep the cable away from the hottest part of the cooker.

## What to buy

Buy Maverick ET-732 or ET-733 probes if you can. Clones can work, but only if they match the specification above. Check the resistance and the plug before you buy, and don't assume a clone has the same temperature rating as the original.

Further discussion on compatible probes and buying sources can be found in the [Parts List section](https://github.com/cwgstreet/cloudSmoker/wiki/Parts-List).

## Labelling probes

The firmware keeps settings and calibration for each probe, so each probe needs to stay with its own jack. Label every probe with a zip-tie label from the Assembly page. Label the cable, not the plug, so the label stays visible when the probe is in the cooker.

## Insert detection

Each jack detects when a probe is plugged in. An unplugged jack reads NO DATA. It doesn't show zero or room temperature. If a plugged-in probe reads NO DATA, reseat the plug and check the plug stop first. See [Troubleshooting](Troubleshooting) if the reading doesn't return.

## Power bank

A power bank should not sit in direct heat or sunlight. Keep it outside the cooker's heat zone, out of the sun if possible. Use a USB-C power bank that can supply 5 V.