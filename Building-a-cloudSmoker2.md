# Building a cloudSmoker2

This page sets out the whole build in order, from ordering the board to the first cook. Each stage links to the page with the detail. Read it through once before you order parts, so you know which stages need tools or time you don't have yet.

If you're receiving a built unit rather than building one, skip to [Quick Start](Quick-Start).

## What you need

Start with the [Parts List](Parts-List). It gives every electronic part, the mechanical hardware and the consumables. Check the enclosure hardware against the [Assembly](Assembly) page before you order, since the heat-set inserts and screws are easy to overlook.

You'll also need:

* A 3D printer or a 3D printing service (for example JLCPCB). The enclosure is printed in PETG. See [3D Printing](3D-Printing) for the orientation and settings.
* A soldering iron with a fine tip, flux, and a heat-set insert tip for the M3 inserts.
* A crimping tool for the JST-XH and DuPont contacts.
* A multimeter.
* A computer with [PlatformIO](https://platformio.org/) installed, for flashing the firmware.

## Build order

1. [Schematic](Schematic) and [Board Stackup](Board-Stackup). Read these before you order the board, so you understand what it does and how it's laid out.
2. [Ordering and Assembly](Ordering-and-Assembly). Order the PCB, and the surface-mount parts if you're having the board assembled.
3. [3D Printing](3D-Printing). Print the base enclosure, the top enclosure and the display capture clip.
4. [PCB Bring-Up](PCB-Bring-Up). Power and test the bare board before you install anything in the enclosure.
5. [Assembly](Assembly). Fit the inserts, wire the probes, display and encoder, and close the enclosure.
6. [Firmware Overview](Firmware-Overview). Flash the production firmware, then check the version in the serial log.
7. [First Setup](First-Setup). Connect the device to WiFi, ThingSpeak and ntfy.
8. [Calibrating Probes](Calibrating-Probes). Calibrate each probe before your first cook.
9. [Running a Cook](Running-a-Cook). Set targets and run a test cook before you rely on the device.

Skip steps 1 and 2 if you've ordered a board from someone else, but check that the board matches the revision in the [Schematic](Schematic) before you start Assembly.

## Testing before the first real cook

Do these before you trust the device for a cook:

* Bring up the board and confirm the power rails before you connect the probes. See [PCB Bring-Up](PCB-Bring-Up).
* Check each probe reads NO DATA when empty and a plausible temperature when plugged in.
* Check the ThingSpeak channel receives values, and that a test notification reaches your phone. See [First Setup](First-Setup#4-test).
* Run a short bench test with a hot-water probe to confirm a done alert.

## Firmware and updates

Boards built from this repository use the official firmware and follow the stable release channel. Once you've flashed a board, it checks for updates at start-up and from Settings. See [Updates](Updates).

If you plan to change the firmware, or publish your own releases, read [Forking and Modifying](Forking-and-Modifying) first. A fork needs its own signing key and update address before its boards can receive updates safely.

<!-- IMAGE: finished board, front and back -->
<!-- IMAGE: completed device on the smoker -->