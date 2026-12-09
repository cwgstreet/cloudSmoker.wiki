# Device Assembly


Once you have a working PCB, the 3D printed enclosure and [required external components and hardware](https://github.com/cwgstreet/cloudSmoker/wiki/Parts-List), it's time to assemble it all together!

:warning: add links here to each step so a reader can jump forward

-----

## 1. Prep 3D printed enclosure
You should have three 3D printed parts that make up the enclosure: 1) base enclosure, 2) top enclosure and 3) display capture clip.  Clean up any excess plastic on the parts as required with a razor blade or exacto knife, paying particular attention to pockets on the base encoder outer face and the display clip, both of which require flat surfaces yet may have bridging or support artefacts that should be removed for flush fittings. 

![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_pair.jpg)
---
## 2. install Heat Set Insert Nuts
Using headed soldering iron (350°F), insert eight M3 x 4mm OD x 5mm L brass heat-set insert nuts into PTEG pockets; four in PCB stand-offs in base enclosure, two in the display capture profile and two in the cylindrical boss features - both on the top enclosure.  I find a purpose made [M3 tip (Virtjoule Hakko FX888D compatible tip for heat set inserts)](https://core-electronics.com.au/heat-set-insert-tips-for-hakko-4-40-m3-and-m5.html) for my soldering iron makes the insert job easy. 

![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/insert_nut_pair.jpg)
![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_insert_nut_pair.jpg)



---
## 3. Mound Round Display
:warning:  **Caution!**  The GC9A01 TFT display is fragile and will break if bent or handled roughly.  

You'll need the GC9A01 round display, the display capture clip, the 1mm OD / 0.5mm ID silicon tubing (used for a gasket) and two M3 x 4mm screws for this step.

Before you begin, take a photo or notes of the display pin silkscreen.  Once the display is mounted, the pin labels are no longer visible and later you will need to know which pin is what when you wire the display up.

Next, do a test fit of the display into the top enclosure profile first.  Align the display face down and gently but firmly and evenly press it into the display profile of the top enclosure.  It should fit snugly and firmly into the profile with no gaps.  

Once you have confirmed the display fit, gently remove the display and set it aside.  Test fit the display capture clip so you understand the correct alignment.  Take the display capture clip and align it so the screw counterbores are facing up and the underside protruding profile aligns with the circular opening.   The clip will lie flat against the insert nuts beneath if you have it oriented correctly.  If it is raised off the insert nuts, spin it 180 degrees and try again.  It is important that you get the alignment right as misalignment can place uneven pressure on your display and break it.

Now onto the assembly.  Take a length of the silicon tubing and feed it circumferentially into the groove in the deepest profile on the top enclosure.  Trim the tubing so the ends perfectly meet while following the circular groove.

If you have not removed the display's screen protector film, do it now.  Next, with the gasket lying in place, gently re-insert the display until it is firmly seated into the profile with the display screen against the tubing gasket. When the screen is in place, turn the enclosure over to the top and examine the screen to confirm that the tube gasket has not slipped out of place - if it has I just use an exacto knife to gently push it back under the bezel and into place.  

Next fit the display capture clip, affixing it with two M3 x 4mm screws.  The screws should be done up until firm but avoid over-tightening, although the clip was designed with hard "stops" so that an overtightened clip simply places the excess pressure plastic to plastic and not onto the fragile screen below.  


![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_display_test_fit.jpg)
![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_display_fitting.jpg)

---

## 4. Install RP-SMA cable
Take the RP-SMA antenna cable and remove nut, lock washer and tooth lock washer from cable bolt.  Insert head through the mounting home near the antenna notch on the base enclosure.  It is a D-hole but I found that I had print tolerances slightly out so bolt will spin but that does not matter.  Thread tooth washer (teeth towards plastic enclosure), lock washer and nut onto cable head bolt.  Tighten it up with an 8mm wrench.  Take the cable and press it into the three pairs of cable guides.

![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/Enclosure_RP-SMA_install.jpg)

---

## 5. Solder JST-XH headers onto PCB
Take PCB and six female JST-XH connectors (specified in table below) and insert them into their corresponding holes on the top component side of the PCB and solder them into place.  

:warning: The JST-XH female connectors are keyed (can only be inserted one way) - ensure that the key slots face towards the centre of the PCB not towards the edges.  The fitted component should align with the rectangular silkscreen landing marking.

Starting from the base of the PCB and working clockwise:

|Component |  Reference Designation | Connects to (marked on silkscreen)|
|:--- |  :--- | :---|
|  J15 |4-pin female JST-XH |MEAT2 / MEAT3 |
|  J11 |4-pin female JST-XH | PIT / MEAT1 |
|  J7  |5-pin female JST-XH  | Encoder |
|  J3  |4-pin female JST-XH | SPI Display |
|  J6  |4-pin female JST-XH  | SPI Display|
|  J1  |4-pin female JST-XH  | UART (unused) |

<br>

![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_solder_prep.jpg)
![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_solder.jpg)

---

## 6. Connect and secure antenna cable to PCB

Place the U.Fl female connector at the end of the antenna cable squarely over the corresponding U.Fl pin on the ESP32 C3 module.  Using your finger or a small flat object (I use the flat join end of pair of tweezers, press squarely down until the female connector snaps onto the male pin.  You probably will hear and feel a click.  

Then take a small zip tie and thread it from the bottom of the PCB up into one of the marked antenna cable stain relief holes, over the antenna cable, and then back down through the adjacent hole where the zip tie can be threaded upon itself and pulled tight to the underside of the pcb. Before pulling tight, confirm there is a bit of slack in the cable and that the cable remains in the cable guides. Once the zip tie is tight use side cutters or similar to trim off the excess zip tie tail and discard. 

![Enclosure outside and inside views](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/PCB_secure_antenna.jpg)


## 7. Prepare Probe Jacks

Clearance is minimal between the PCB edge and the probe jacks so it is best if the jacks are wired up and installed first into the base enclosure before the PCB is mounted on the standoffs.   I strongly recommend using an extremely pliable silicon coated wire for the cloudSmoker2 connections. I originally tried to use my usual Adafruit PVC Coated multi strand 22AWG wire and found it was far too stiff for the tight bends required to fit in the cloudSmoker2 enclosure.  I switched to this wire and it worked fantastic:  [BNTECHGO 24 AWG Silicone Wire Kit 10 Color Each 10ft Stranded Tinned Copper](https://www.amazon.com.au/dp/B01LY9OC10?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1). This **silicon coated** wire features 40 strands of 0.08mm tinned copper with a 1.7mm outer diameter

:warning:  The silicon wire sheath is typically thicker than standard PVC wire coatings so I highly recommend going down to 24 AWG wire gauge size so that the silicon wire will still fit well in the JST-XH and Dupont crimps, as they're sized, not by the metal wire, but by the _insulation OD_ and the _conductor cross-section_ that fits in the crimp barrel wings.  The BNTECHGO 24 AWG 1.7mm OD is about as large as you would want for JST-XH crimps while its 3A current capacity is more than adequate for the cloudSmoker2 device.


### 7a. Short Probe Jack Terminals 1 & 3
The Same Sky MJ1-2502 jack has a normally closed Single Pole Single Throw (NC SPST) switch that handles both signal routing and plug detection.  The jack has three terminals - refer to diagram below.  Terminal 1 (Sleeve) and 3 (Tip Switch) are wired to ground and Terminal 3 (Tip) is wired to the thermistor probe signal.  So when no probe plug is inserted, the centre terminal 2 (Tip) is shorted to Terminal 3 (Tip Switch). Inserting a plug breaks this short and causes the switch to read the Terminal 2 thermistor signal.

First, familiarise yourself with the required jack orientation - it will only fit one way.  With the outer jack holes in the base enclosure facing you, the fitted jack body will be horizontal with the terminals facing left.  The jacks fit into the inside enclosure wall sleeve hole and will seat into a small rectangular recess in the enclosure wall.  Test fit each jack before proceeding further.  

I saved space on the PCB JST-XH thermistor connector by only routing ground and signal (two pins) while the jack has three terminals.  This is not really an issue as Terminal 1 (Sleeve) and Terminal 3 (tip switch) are both connected to ground.  Therefore you will need to actively short Terminal 1 to Terminal 3 by soldering a short bridge wire between these terminals.

For **each** of the four jacks:
  1) Choose a bright colour silicon wire, I used yellow, and cut a short bridging wire from that is approximately 14mm long.  Using wire strippers, trim the insulation off 2mm of each end and twist the strands together.  You will use this to short Terminal 1 and 3 which are 9.5mm apart.
  2) Tin the wire ends and each of the three jack terminals using flux and solder. 
  3) Take the coloured short bridging wire and bend the tinned ends down at 90 degrees.
  4) Tin each of the three terminals on each of the four jacks with flux and solder.  On terminals 2 and 3, tin the side opposite to the sleeve as you will want to solder the wires on this side to provide the greatest working room.
  3) Place the wire between between Terminals 1 and 3 parallel and as close to the jack body as possible. Holding the wire body with tweezers or your fingers, solder the wire on each end to the terminals as shown in the diagram and photo.  
  4) (optional but recommended) Using a multimeter in continuity mode, confirm that all three terminals and the sleeve on an unplugged jack are shorted and in continuity.  Terminal 2 (tip) will only go to signal when a probe plug is inserted and the tip switch disconnects.

![Shorted probe jack](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/probe_jack_shorted_pair.jpg)

## 7b. Solder Wires to Probe Jack

For **each** of the four jacks:
  1) Cut two equal ~55mm lengths of silicon wire, ideally one black (ground) and one coloured (thermistor signal).  You will require four black and four coloured wires total.
  2) Using wire strippers, trim approximately 2mm of insulation off each end of the wires and twist the strands together.
  3) On one end only, tin the bare wire with flux and solder
  4) Solder the black wire to Terminal 3 on the pre-tinned terminal side opposite the sleeve
  5) Solder the coloured signal wire to the centre Terminal 2 on the pre-tinned terminal side opposite the sleeve
  6) Once cooled, take short sections (<5mm) of shrink tubing and slide over wires until it seats over top of the terminal and soldered wires.  Use a heat gun or similar to shrink the tubing tightly in place. 


### 7c. Install JST female connectors.

1) Strip around 2mm of insulation off the unsoldered end of the wires affixed to the probe jacks.  Lightly twist the strands together.
2) Using an appropriate crimping tool, crimp a female JST-XH pin onto the end of each wire (eight in total).  Lightly pull the crimp to ensure it is well seated.
:warning:  crimping can be a bit tricky for those not experienced but there are lots of instruction videos online.  I highly recommend getting a good crimping tool as it makes all the difference in getting a good crimp and not deforming the pin.  I use an [Engineer SN-01BM Ratchet Crimper](https://www.amazon.com.au/dp/B019ARWWFY?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) tool.
3) Mount the four jacks, in turn, into the base enclosure holes with the terminals pointing to the left and the jack body seated into the rectangular recess in the enclosure wall.  Tighten the nut onto the outside of the sleeve with small pliers or similar until firm.
4) Take two JST-XH keyed 4-pin female connectors - each connector will have two jacks / four pins wired to it.  For correct firmware probe recognition, it is critical that the keyed JST-XH connectors are wired up to match the PCB silkscreen and enclosure markings (From left to right: FP=PIT, M1 = Meat1, M2 = Meat2 and M3 = Meat3).  The connector keys face inward to the PCB and the wires alternate (left to right) ground to signal.  You can confirm ground with a multimeter if in doubt.  T
    a) Take the first 4-pin connector which will connect the PIT and Meat1 jacks (left-most on PCB).  Align the connector so the keys face inwards to the pcb.  Take the black ground wire from the PIT (P) jack and insert the crimped pin into the left hin hole so that the pin barb faces towards you and towards the connector body catch opening.  Push it firmly in until it seats and the barb catches.  Then do similar with the coloured signal PIT jack pin.  Then the Meat1 black wire ground pin and finally the coloured signal wire pin.  Firmly push the JST connector into the socket on the PCB
    b) Repeat inserting the pins with the second female 4-pin keyed JST-XH connector, from left Meat2 and then Meat3 jacks.  Then seat the connector into the PCB male socket.

![wiring jacks](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/solder_wire_to_jacks_pair.jpg)
![adding crimps to jack](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/wiring_jacks_pair.jpg)

## 8. Mount PCB to base enclosure

Now that the limited clearance probe jacks are mounted and wired, we are in a position to mount the PCB to the standoffs. 

Take the PCB and, as required, push the antenna cable back in between the cable guide pairs as you align the protruding USB-C connector into corresponding pocket in the base enclosure's side wall.  The PCB mounting holes should then line up over the standoffs containing the brass insert nuts installed in Step 2.  Take four M3 x 4mm screws and mount the PCB to the standoff's.  Tighten only until the screw goes firm to avoid over-tightening the screws and damaging the PCB.  

![mounting jacks and pcb](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mounting_jacks_and_pcb_pair.jpg)

## 9. Mount and wire up rotary encoder

Next, it is time to wire up the next peripheral; the EC11 rotary encoder.  One 

  1) First, fit the encoder module to the enclosure.  Take the rotary encoder board and remove the knob, nut and washer and place them aside.  Push the encoder shaft up through the top enclosure shell's encoder hole and reinstall washer, tighten nut firmly with wrench and then re-fit the knob.  
  2) Cut five ~70mm lengths of different coloured silicon wire.  Ideally this will include black=ground and red=VCC.  Using a wire stripper, trim approximately 2mm of the wire sheath off each end and twist the strands together.  Repeat on all five wire lengths.
  3) Using your crimping tool, crimp JST-XH female pins to one end of the five wire lengths.  Then seat these into the keyed JST-XH 5-pin female connector, paying attention to where the ground (black) and VCC (red) wires go based on the PCB silkscreen reference.
  4) Using your crimping tool, crimp DuPont female pins to the free end of each wire.  Looking at the EC-11 encoder module silkscreen and the PCB silkscreen, insert the DuPont pins into a five-pin female housing **ensuring that signals match between PCB and EC-11 silkscreen**
  5) Finally, plug the keyed JST-XH female connector onto the PCB.  Then plug the non-keyed female DuPont connector onto the EC-11 encoder pins, ensuring that the orientation is correct so that signals match between PCB and encoder.

 ![encoder installation](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mount_encoder_triple.jpg)
 ![wire encoder](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/encoder_wired.jpg)



## 9. Wire up display
Connecting the display is similar to the encoder step above, except the display has eight pins so we will use two 4-pin JST-XH headers and two 4-pin DuPont female headers, each mounting side by side.   I won't repeat the steps above as they essentially are the same for this step as they were for wiring up the encoder module.

:warning: **Ensure that signals match PCB silkscreen to Display silkscreen.**  Unfortunately, the display pin silkscreen is not visible once the display is mounted so hopefully you took a picture or notes earlier or alternatively consult the manufacturer's website to confirm pin order.

 ![wire display](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/display_wired.jpg)


## 10. Mount top enclosure to base enclosure

The two enclosure shell sections are now wired together.  Without pulling on the wires, take the top enclosure and align the protruding cylindrical bosses over the receiving pockets on the base shell and they start to engage.  Use your fingers to gently tuck in the wires into the gaps beside the PCB.  Once the wires are clear, push the top shell straight down onto the base enclosure until you feel the snap fit catches click.  Turn over the joined enclosure and use two M3 x 10mm flat wafer-head screws to lock the base and top shells together.

 ![mount top to base enclosure](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/image.jpg)


## 11. Glue magnets into base

The final assembly step is to glue the eight 12x2mm (nominal) neodymium magnets into the pockets on the base.  To avoid a magnet jumping out and smearing glue onto the base shell (easier than you think with strong magnets), it is recommended to first mask off the base using painters tape or paper leaving only the magnet pockets exposed.   Using super glue, or - even better - a higher temperature epoxy, place a light coating of adhesive in the base of each magnet pocket.  Then, keeping a consistent magnet polarity orientation, press a magnet into each hole.  Leave enclosure alone to cure for 12 hours for optimal glue strength.  Remove mask.


 ![glue magnets to base](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/glue_magnets.jpg)


## 13.  Mount antenna
Take antenna and thread onto RP-SMA connector bolt protruding from the enclosure notch.  Align so that it folds down on top side of case and then tighten firmly by hand.


 ![mount antenna](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/mount_antenna.jpg)


## 14.  Flash code
<AI to write>

## 15.  Test
<AI to write>