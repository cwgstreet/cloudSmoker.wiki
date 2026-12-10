# Device Assembly

Once you have a working PCB, the 3D printed enclosure and [required external components and hardware](https://github.com/cwgstreet/cloudSmoker/wiki/Parts-List), it's time to assemble it all together.

## Steps

- [Device Assembly](#device-assembly)
  - [Steps](#steps)
  - [1. Prep 3D printed enclosure](#1-prep-3d-printed-enclosure)
  - [2. Install heat-set insert nuts](#2-install-heat-set-insert-nuts)
  - [3. Mount round display](#3-mount-round-display)
  - [4. Install RP-SMA cable](#4-install-rp-sma-cable)
  - [5. Solder JST-XH headers onto PCB](#5-solder-jst-xh-headers-onto-pcb)
  - [6. Connect and secure antenna cable to PCB](#6-connect-and-secure-antenna-cable-to-pcb)
  - [7. Prepare probe jacks](#7-prepare-probe-jacks)
    - [7a. Short probe jack terminals 1 and 3](#7a-short-probe-jack-terminals-1-and-3)
    - [7b. Solder wires to probe jack](#7b-solder-wires-to-probe-jack)
    - [7c. Install JST female connectors](#7c-install-jst-female-connectors)
  - [8. Mount PCB to base enclosure](#8-mount-pcb-to-base-enclosure)
  - [9. Mount and wire up rotary encoder](#9-mount-and-wire-up-rotary-encoder)
  - [10. Wire up display](#10-wire-up-display)
  - [11. Mount top enclosure to base enclosure](#11-mount-top-enclosure-to-base-enclosure)
  - [12. Glue magnets into base](#12-glue-magnets-into-base)
  - [13. Mount antenna](#13-mount-antenna)
  - [14. Flash code](#14-flash-code)
  - [15. Test](#15-test)
- [Probes](#probes)
  - [Probe Zip-Tie Labels](#probe-zip-tie-labels)
  - [Probe Plug Stops](#probe-plug-stops)
  - [Probe Spools](#probe-spools)

---

## 1. Prep 3D printed enclosure

You should have three 3D printed parts: the base enclosure, the top enclosure and the display capture clip. Clean up any excess plastic with a razor blade or craft knife. Pay particular attention to the pockets on the base encoder outer face and the display clip. Both need flat surfaces, and bridging or support artefacts in them will stop the parts fitting flush.

![Printed enclosure parts, outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_pair.jpg)

---

## 2. Install heat-set insert nuts

Using a soldering iron set to 350°F (177°C), insert eight M3 brass heat-set inserts (5 mm OD x 4 mm long) into the PETG pockets. Four go in the PCB standoffs in the base enclosure. Two go in the display capture profile and two in the cylindrical bosses, both on the top enclosure.

I find a purpose-made [M3 tip for Hakko FX888D-compatible irons](https://core-electronics.com.au/heat-set-insert-tips-for-hakko-4-40-m3-and-m5.html) makes the insert job easy.

![Heat-set insert nut locations](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/insert_nut_pair.jpg)
![Heat-set insert nut locations](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_insert_nut_pair.jpg)

---

## 3. Mount round display

:warning: **Caution:** The GC9A01 TFT display is fragile and breaks if bent or handled roughly.

You'll need the GC9A01 round display, the display capture clip, 1 mm OD / 0.5 mm ID silicone tubing (used as a gasket) and two M3 x 4 mm screws.

Before you begin, photograph or note the display's pin silkscreen. Once the display is mounted the labels are no longer visible, and you'll need them when you wire the display.

Test fit the display into the top enclosure's display profile, face down. Press it in gently but firmly and evenly. It should seat snugly with no gaps.

Remove the display and set it aside. Test fit the display capture clip to confirm the alignment. The screw counterbores face up, and the protruding underside of the clip lines up with the circular opening. If the clip is oriented correctly it lies flat on the insert nuts. If it sits raised, turn it 180 degrees and try again. Get the alignment right, because a misaligned clip puts uneven pressure on the display and can break it.

Now the gasket. Feed a length of silicone tubing around the groove in the deepest profile of the top enclosure. Trim it so the ends meet cleanly.

Remove the display's screen protector film if you haven't already. With the gasket in place, press the display back in until it sits firmly in the profile, screen against the tubing. Turn the enclosure over and check the screen side to make sure the gasket hasn't slipped. If it has, use a craft knife to ease it back under the bezel.

Fit the display capture clip and secure it with two M3 x 4 mm screws. Tighten until firm but don't overtighten. The clip has hard stops, so overtightening only pushes plastic onto plastic and doesn't load the screen.

![Display test fit in top enclosure](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_display_test_fit.jpg)
![Display fitted with capture clip](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_display_fitting.jpg)

---

## 4. Install RP-SMA cable

Remove the nut, lock washer and tooth lock washer from the RP-SMA cable's bolt. Ensure the cable is tightened into the bolt connector.  Push the bolt head through the mounting hole near the antenna notch on the base enclosure. The hole is D-shaped. My prints came out slightly off, so the bolt can spin. That doesn't matter.

Thread the tooth washer onto the bolt with its teeth towards the plastic, then the lock washer and nut. Tighten with an 8 mm wrench. Press the cable into the three pairs of cable guides.

![RP-SMA cable installed in base enclosure](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_RP-SMA_install.jpg)

---

## 5. Solder JST-XH headers onto PCB

Insert six female JST-XH connectors into their holes on the component side of the PCB and solder them in place. The table lists each one.

:warning: The JST-XH connectors are keyed so only fit one way. Make sure the key slots face the centre of the PCB, not the edge. Each connector should sit within its rectangular silkscreen outline.

Starting from the base of the PCB and working clockwise:

| Component | Reference designation | Connects to (marked on silkscreen) |
|:--- |:--- |:--- |
| J15 | 4-pin female JST-XH | MEAT2 / MEAT3 |
| J11 | 4-pin female JST-XH | PIT / MEAT1 |
| J7 | 5-pin female JST-XH | Encoder |
| J3 | 4-pin female JST-XH | SPI display |
| J6 | 4-pin female JST-XH | SPI display |
| J1 | 4-pin female JST-XH | UART (unused) |

![PCB with headers ready to solder](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_solder_prep.jpg)
![Soldering JST-XH headers](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_solder.jpg)

---

## 6. Connect and secure antenna cable to PCB

Line up the U.FL connector at the end of the antenna cable squarely over the U.FL pin on the ESP32-C3 module. Press straight down with a finger or the flat inner end of a pair of tweezers until the connector snaps onto the pin. You should hear and feel a click.

Then secure the cable with a small zip tie. Thread the tie from the underside of the PCB up through one of the marked strain-relief holes, over the antenna cable, and back down through the adjacent hole. Pass the tail back through its own head and pull it tight against the underside of the PCB. Before you tighten it, check that the cable has a little slack and still sits in the cable guides. Trim the excess tail with side cutters and discard it.

![Antenna cable secured to PCB](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_secure_antenna.jpg)

---

## 7. Prepare probe jacks

The probe jacks must be wired and installed in the base enclosure before the PCB goes on the standoffs. Clearance between the PCB edge and the jacks is minimal.

Use a very pliable silicone-coated wire. My usual PVC-coated 22 AWG multi-strand wire was too stiff for the tight bends in this enclosure. The wire that worked is the [BNTECHGO 24 AWG Silicone Wire Kit](https://www.amazon.com.au/dp/B01LY9OC10?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1). It has 40 strands of 0.08 mm tinned copper and a 1.7 mm outer diameter.

:warning: Silicone sheath is thicker than standard PVC, so use 24 AWG to keep the wire inside the JST-XH and DuPont crimps. Crimps are sized by the insulation OD and the conductor that fits the barrel, not by the wire gauge alone. A 1.7 mm OD wire is about the largest that fits JST-XH crimps comfortably, and its 3 A rating is more than enough for this device.

### 7a. Short probe jack terminals 1 and 3

The Same Sky MJ1-2502 jack has a normally closed single-pole single-throw (NC SPST) switch that handles both signal routing and plug detection. The jack has three terminals, shown in the diagram below. Terminal 1 (sleeve) and terminal 3 (tip switch) are wired to ground. Terminal 2 (tip) carries the thermistor signal.

With no plug inserted, terminal 2 is shorted to terminal 3. Inserting a plug breaks that short, so the PCB reads the thermistor on terminal 2.

Test fit each jack before going further. With the outer jack holes in the base enclosure facing you, the jack body sits horizontally with the terminals facing left. It fits into the inner wall's sleeve hole and seats in a small rectangular recess.

The PCB's thermistor connector routes only ground and signal, two pins, while the jack has three terminals. Terminals 1 and 3 both connect to ground, so you need to bridge them yourself by soldering a short wire between them.

For each of the four jacks:

1. Cut a bridging wire about 14 mm long from a bright colour of silicone wire. I used yellow. Strip 2 mm from each end and twist the strands together. The bridge joins terminals 1 and 3, which are 9.5 mm apart.
2. Tin the wire ends and the three jack terminals with flux and solder.
3. Bend the tinned ends of the bridge down at 90 degrees.
4. Tin each terminal. On terminals 2 and 3, tin the side opposite the sleeve, since that gives you the most working room for the wires.
5. Place the bridge wire between terminals 1 and 3, parallel to the jack body and as close to it as you can. Hold the wire with tweezers and solder each end to its terminal, as the diagram and photo show.
6. (Optional but recommended) Use a multimeter in continuity mode to check that terminals 1, 2 and 3 and the sleeve are all in continuity on an unplugged jack. Terminal 2 connects to the signal only when a plug is inserted and the tip switch opens.

![Probe jack with shorting bridge](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_jack_shorted_pair.jpg)

### 7b. Solder wires to probe jack

For each of the four jacks:

1. Cut two ~55 mm lengths of silicone wire, one black (ground) and one coloured (thermistor signal). You need four of each in total.
2. Strip about 2 mm of insulation from each end and twist the strands together.
3. Tin one end of each wire with flux and solder.
4. Solder the black wire to terminal 3, on the tinned side opposite the sleeve.
5. Solder the coloured wire to the centre terminal 2, on the tinned side opposite the sleeve.
6. Once cooled, slide a short piece of shrink tubing (under 5 mm) over the terminal and the solder joints. Shrink it with a heat gun until it's snug.

### 7c. Install JST female connectors

1. Strip about 2 mm of insulation from the free end of each wire that goes to the probe jacks. Lightly twist the strands.
2. Crimp a female JST-XH pin onto each wire, eight in total. Pull each crimp gently to confirm it's seated.

:warning: Crimping takes practice, and there are plenty of instruction videos online. A good ratchet crimper makes a real difference: you get a solid crimp without deforming the pin. I use an [Engineer SN-01BM ratchet crimper](https://www.amazon.com.au/dp/B019ARWWFY?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1).

3. Mount each jack into its hole in the base enclosure, terminals to the left and the jack body seated in the rectangular recess. Tighten the nut on the outside of the sleeve with small pliers until firm.
4. Make up two keyed 4-pin JST-XH female connectors, each with two jacks (four pins) wired to it. The order matters because the firmware uses it to recognise each probe. Match the PCB and enclosure markings: from left to right they are PIT (Enclosure Label: P), Meat 1 (M1), Meat 2 (M2) and Meat 3 (M3). The connector keys face the PCB, and the pins alternate ground and signal. If you're unsure which wire is ground, check with a multimeter.

   a) The first connector takes the PIT and Meat 1 jacks, the left-most pair on the PCB. Orient it with the keys facing the PCB. Insert the PIT ground pin into the left-hand hole first, with the barb facing the latch opening in the connector body. Push it in until it seats and the barb catches. Then insert the PIT signal pin, the Meat 1 ground pin and the Meat 1 signal pin, in that order. Push the connector firmly into the PCB socket.

   b) Repeat with the second connector for Meat 2 and Meat 3, using the same pin order. Then seat it in the PCB socket.

![Wiring the probe jacks](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/solder_wire_to_jacks_pair.jpg)
![Adding crimps to the probe jacks](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/wiring_jacks_pair.jpg)

---

## 8. Mount PCB to base enclosure

With the probe jacks wired and mounted, the PCB can go on the standoffs.

Push the antenna cable back between its guide pairs. Align the USB-C connector with its pocket in the base enclosure's side wall. The PCB mounting holes should line up over the standoffs with the brass insert nuts from step 2. Fit four M3 x 4 mm screws and tighten each one until it just goes firm. Stop there, or you risk cracking the PCB.

![PCB mounted on base enclosure standoffs](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mounting_jacks_and_pcb_pair.jpg)

---

## 9. Mount and wire up rotary encoder

The next peripheral is the EC11 rotary encoder.

1. Fit the encoder to the enclosure. Remove the knob, nut and washer from the encoder and set them aside. Push the encoder shaft through the encoder hole in the top enclosure, refit the washer, and tighten the nut firmly with a wrench. Then refit the knob.
2. Cut five ~70 mm lengths of differently coloured silicone wire. Ideally one is black for ground and one is red for VCC. Strip about 2 mm from each end and twist the strands together. Do this for all five wires.
3. Crimp JST-XH female pins onto one end of each wire. Seat them in the keyed 5-pin JST-XH female connector, matching ground (black) and VCC (red) to the PCB silkscreen.
4. Crimp DuPont female pins onto the free end of each wire. Insert them into a five-position DuPont housing, checking that the signals match the PCB and EC11 silkscreen.
5. Plug the keyed JST-XH connector onto the PCB. Plug the DuPont housing onto the EC11 pins, checking the orientation so that the signals match the PCB.

![Encoder installation](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mount_encoder_triple.jpg)
![Encoder wired](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/encoder_wired.jpg)

---

## 10. Wire up display

Wiring the display follows the same method as the encoder, except the display has eight pins. Use two 4-pin JST-XH headers and two 4-pin DuPont housings, mounted side by side. The steps are otherwise the same as step 9, so I won't repeat them.

:warning: **Make sure the signals match the PCB silkscreen and the display's pin labels.** The display labels aren't visible once it's mounted. If you didn't take a photo or notes in step 3, check the manufacturer's pin-out before you connect anything.

![Display wired to PCB](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/display_wired.jpg)

---

## 11. Mount top enclosure to base enclosure

The two shells are now wired together. Without pulling on the wires, align the cylindrical bosses on the top enclosure with the receiving pockets in the base. They'll start to engage. Tuck the wires into the gaps beside the PCB. Once they're clear, push the top shell straight down until the snap-fit catches click.

Turn the joined enclosure over and fit two M3 x 10 mm ultra-thin wafer-head screws to lock the two shells together.

![Top enclosure mounted on base enclosure](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/image.jpg)

---

## 12. Glue magnets into base

Glue the 12 x 2 mm (nominal) neodymium magnets into the pockets in the base.

Strong magnets can jump and smear glue across the base shell. Before you start, mask the base with painter's tape or paper, leaving only the magnet pockets exposed.  Avoid keeping the magnet stack in your hand as you place the magnets as the stack is a major culprit at pulling magnets out of their pocket!

Put a light coat of adhesive in the bottom of each pocket. Super glue works, but a higher-temperature epoxy is better. Press each magnet in, keeping the polarity the same for all eight. Leave the enclosure undisturbed for 12 hours to cure, then remove the mask.

![Magnets glued into base](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/glue_magnets.jpg)

---

## 13. Mount antenna

Thread the antenna onto the RP-SMA connector bolt protruding from the notch in the enclosure. Fold it down over the top of the case, then tighten it by hand. Don't use a tool.

![Antenna mounted on enclosure](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mount_antenna.jpg)

---

## 14. Flash code

Flash the production firmware over USB. Don't use the debug environment for a unit you'll use for cooks or give away, because the debug build includes bench commands.

1. Connect the PCB to your computer with a USB-C cable.
2. Check out the release you're shipping, using its release tag rather than `main`.
3. In PlatformIO, build and upload the `cloudsmoker2` environment with `pio run -e cloudsmoker2 -t upload`.
4. Open the serial monitor and check the boot log shows the expected version, for example `firmware 1.2 (version 102)`.

After the first flash, updates come over the air. See [Updates](Updates) for how that works.

---

## 15. Test

Run these checks before the first real cook. Power the device from a USB-C power bank.

* The splash screen appears, and the display is clear across its full area.
* Turning the encoder moves between screens, and pressing it selects.
* Each probe jack reads NO DATA when empty. Insert a probe and it reads a temperature.
* At room temperature, all four probes read plausibly and within a few degrees of each other.
* Pairing from a phone shows the six-digit passkey on the display.
* The device connects to WiFi and uploads to ThingSpeak. Follow [First Setup](First-Setup) for the steps.
* A test notification arrives on your phone through ntfy.
* A meat probe in hot water above a low done target sends one done alert, not a repeat.

If a check fails, see [Troubleshooting](Troubleshooting).

# Probes



## Probe Zip Tie Labels
The cloudSmoker2 firmware employs several features that are **_probe-specific_** so it must be able to differentiate probes.  On the cloudSmoker2 device, the jacks are labeled from left to right:  Pit (P), Meat1 (M1), Meat2 (M2) and Meat(3).  

I have modified an open source 3D print file to print [zip-tie style probe labels](https://github.com/cwgstreet/cloudSmoker/blob/main/Enclosure/print_files/zip_probe_labels/zip-probe_label-v2-w12-30x35(4%20labels).3mf).  Print these off and affix unique labels to each of your probes to differentiate them.

![Probe Zip Tie Lables](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_zip-tie_labels.jpg)


## Probe Plug Stops
The Same Sky Probe jacks are designed for an 11 mm long plug.  Unfortunately, the Maverick ET-732/733 probes have a longer 15 mm plug.  I have found that using the over-length plug may interfere with the tip properly seating, leading to connection or insert-detection errors.  To mitigate this, I provide a simple 3D printable ~4mm [plug sleeve stop](https://github.com/cwgstreet/cloudSmoker/blob/main/Enclosure/print_files/probe_plug_stop/probe_plug_stop.3mf) that slides over the plugs and limits their insertion length to 11mm max.  The print is simple and quick; consumes negligible filament and prints in just a few minutes.

![Probe Plug Stops](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_plug_stops.jpg)


## Probe Spools
The cloudSmoker2 is configured to work with specific probes:  Maverick ET-732/733 or compatible clones.  An open-source [3D printable probe spool](https://github.com/cwgstreet/cloudSmoker/blob/main/Enclosure/print_files/probe_spools/probe_spools-two_colours.3mf) is provided for handy storage.  These spool holders snap together and the file contains spool components  for four probes.  Note you may have to drill out the probe holder openings with a 5mm drill to ensure a smooth insert.

![Probe Spool](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_spools_triple.jpg)
