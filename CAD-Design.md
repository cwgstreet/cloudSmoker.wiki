# Enclosure Design

The custom enclosure was designed using FreeCad v1.1.3 (and later v1.1.4) for 3D printing on my Prusa Mk3s+ printer.   

A mechanical CAD (MCAD) design process was followed where each component (pcb, thermistor jacks, rotary encoder, round GC9A01 TFT display, 2.4 Mhz folding antenna and SMP-PR coax cable) were first individually modelled to allow geometry to be projected onto the enclosure for accurate cutouts and also to optimise component fits / clearances.  This level of modelling detail also greatly helped with minimising the enclosure size.

## Design Features

* Filament: PTEG for heat stability, strength and flexibility
* Shell thickness: 3mm
* Snapfit top and bottom enclosure shells with single pry notch opening designed for a plastic splodge pry-tool
* Brass heatset insert nuts (M3 x 4m length x 5mm OD) for PCB standoff and display clip fasteners
* Mounting options:  
    * Magnetic Base - adhere to non-heated metallic surfaces like pellet hopper 
    * Lanyard Loop - suspend cloudSmoker2 off grill handles, etc.
* Multi-colour logo integrated into enclosure top and text embossing for jacks 

## FreeCad Design 

### Overview

My FreeCad modelling process primarily uses the Part Design workbench workflow.  I predominantly follow a best-practice FreeCad modelling workflow to make the model as robust as possible and particularly to avoid the Topological Naming Problem (TNP) which can easily break models during subsequent editing and future customisation.  

FreeCad's VarSet features were used to provide an easily customisable parametric design approach to facilitate future model customisation.  A VarSet is a dedicated object in FreeCad that stores custom user-defined parameters to drive parametric models directly from the project tree. Not only does this make model dimensions more explicit, this approach should facilitate tweaking of the model dimensions and tolerances to suit other 3D printers.  

In general, I avoid referencing sketches directly to model faces, preferring to use Attachment Offsets instead, where possible linked to VarSet dimensions.  This will improve model robustness (avoid TNP issues) and better facilitate future customisation although major edits may still cause TNP errors or other model breakages that will have to be resolved.  Take your time here and fix errors by working sequentially down the tree.  The dependency graph may be useful. 

Finally, I mostly delay adding small scale final features, such as chamfers and fillets, until the end of the modelling process as these features commonly break models when added early.  If you want to customise the enclosure model beyond tweaking the VarSet dimensions, it may be a good idea to delete all the chamfer / fillet features from the tree first, make your customisations and then manually add these features back in at the end.


### Model Features
This section discusses some key elements of the design features.

#### Enclosure Snap-fit Calibration
I use brass heat-set insert nuts (M3 x 4m length x 5mm OD)and M3 screws for both the display clip and also to affix the PCB onto the base enclosure standoffs.  

Rather than use fasteners to join the top and base enclosure shells, I alternatively employed a Snap-fit approach.  This hides fasteners to give the enclosure a cleaner look.  Snap-fit works particularly well when, like cloudSmoker2, the enclosure will only be rarely disassembled.

I deliberately designed closely fitting snap-fit joins which bind the top and base shells very tightly together but may also makes it a bit difficult to separate the first few times - a pry bar notch was added to make the shells easier to break apart without damaging the enclosure.  I did find that after breaking the shells apart two or three times, further disassembly became easier where eventually I could even break them with a fingernail.  

The snap-fit catch and pocket design can be a little tricky to achieve a tight "snap" fit and may need to be adjusted for your 3-D printer.  The snap fit parameters captured in the FreeCad model VarSet are what worked best for me and a recommended starting point.  To speed up this calibration process and to save on filament, I have provided a small sized snap-fit test model that will print out in 30 minutes versus the full base and top enclosure models which will take in excess of seven hours to print.  I suggest to start with the dimensions I have in the model but if they are too loose / tight, use the test snap-fit model to quickly work out the best catch and pocket dimensions for your printer.  Note the snap_fit test model also contains a magnet pocket to work out setting depth that will best work for your magnets given variations in magnet size and strength (see magnet discussion below).

You may find, as I did, the small model may only get you close to required snap-fit dimensions and final tuning will have to be completed on the full print.

#### Antenna Cutout
The antenna I chose folds 90 degrees, so I added a cut-out notch in the enclosure to mount the antenna so that it will fold flat onto the top of the enclosure for storage.  If you use a different antenna, you may need to adjust the enclosure dimensions for this - this is provided for in the VarSet parameters.

#### SMP-RP coax cable guides

The antenna is connected by a 150mm long SMP-RP coax cable that terminates on the pcb (U.fl connector as part of the ESP32 module).  The base enclosure has three small vertical pins that act as cable guides.  These were careful placed to ensure that maximum bending radius of the cable (per datasheet) is never exceeded.  In the final model, I ended up adding three sets of two closely spaced cable guide pins to better capture the cable.

#### Display capture and retention  (**move this to assembly?**)

Accurately modelling the round 1.28" TFT (GC9A01 Driver IC) display was critical so that the multi-profiled display would lie flush against the top enclosure bevel.  These displays are notoriously fragile and the modelled fit is accurate but tight so **care is needed to avoid breakage.**
  1) I use 1 mm OD / 0.5 mm ID silicon tubing as a display protection gasket (I have modelled a small gasket capture channel in the bezel lip for this tubing)
  2) carefully push the display into the profiled cut-out - the fit will be tight but the display will not break if even firm pressure is applied
  3) be cautious in tightening the display clip down as you want to firmly capture the display, not break it.  I've sought to design the capture clip so it tightly binds plastic to plastic without placing further stress on the display screen but this may not occur if you do not get the display fully seated in the top enclosure display profile.

#### cloudSmoker2 logo

The cloudSmoker2 logo is modelled as an **aligned** but fully separate object (and separate step file) to facilitate multi-colour printing with my aging single nozzle printer.  If you have a multi-colour / multi-filament printer, adjust the model as required for your printer.


#### Thermal Management & Enclosure Ventilation

The cloudSmoker2 device should not thermally throttle under normal BBQ monitoring conditions and, as such, enclosure ventilation holes are not required.

The TLV76733 LDO voltage regulator is the only significant heat source, dissipating approximately 170mW typical (5V-to-3.3V at 100mA average) and 680mW during peak WiFi transmission bursts. With temperature measurements and cloud transmissions only occurring every 90–180 seconds, the device is in standby most of the time so the average dissipation remains low. As such, the LDO's thermal design is adequate where the exposed pad and ground stitching to the internal ground plane provide effective passive heat dissipation. Additionally, the ~25mm air gap above the PCB, combined with outdoor operation and the PTEG enclosure material, support sufficient convection without forced ventilation. Consequently, enclosure ventilation holes are not required and it is best to seal the enclosure completely to prevent moisture and dust ingress. 


#### Magnetic Base
:warning: revise and update for ten 12x2 magnets!  add Sliding disclaimer
The base enclosure is designed for magnetic attachment which is useful if you have a _**cool**_ metal surface near your smoker setup to affix the device upon; for example, my son uses a Traeger pellet smoker and the pellet hopper does not heat up, making a perfect attachment point for the cloudSmoker2 enclosure. 

Getting the magnets right was surprisingly tricky and highly dependent on your magnet type, size and holding strength.  The neodymium magnets I had on hand were low cost magnets sourced from  AliExpress so probably not the best quality and rather undersized at 6mm diameter x 1.65mm nominal (measured) thickness.  To compensate for smaller / weaker magnets, my design used a magnet array where several closely spaced magnets are a proxy as a larger magnet.  

The FreeCad base enclosure model's magnet size and setting depth is easily changed within the VarSet parameters however changing the magnet dimensions, array placement, or number of magnets used will likely require editing the underlying sketch.  I originally intended to have the magnets full encased within the base enclosure PTEG 3mm shell; where the distance between the magnet and the outer enclosure face is specified as a VarSet parameter (_**magnet_to_face_setting_depth**_).  I initially started with a 0.6mm setting depth and found that this gap was too great to achieve a strong magnetic attraction with the small neodymium magnets I have on hand.  

To achieve stronger holding forces, I ended up changing the setting depth to zero; where the magnets are no longer fully enclosed.   As a result, one face of the magnet is now exposed on the base enclosure bottom face and, unlikely earlier fully embedded magnet variants, requires that the magnets are super glued into place (note my magnets are 1.65mm thickness vs a 2mm magnet pocket, so once glued, they are still marginally recessed into the base).

I have added a single magnet pocket into the quick printing snap-fit_test model, which may be useful in quickly tuning magnet setting depth as well as the snap fit parameters although I personally found the test print only marginally useful to determine my magnet setting parameters.

Magnet Design:
   * magnet array in base enclosure (pockets) - can be fully encased to exposed, depending on your VarSet magnet values.  Note that since enclosure shell thickness is 3mm, maximum magnet thickness is recommended to 2.2mm which will allow 0.4 mm (two layers at 0.2mm/layer QUALITY print settings).
   * neodymium magnets: I used 6mm diameter x 2mm thick (nominal / advertised); 6mm x 1.65mm actual (measured - calipers)
    * Magnet array:  2-magnets set along a 45 deg line radiating from each corner of the enclosure; dual magnets closely spaced together to increase holding strength
   * 5 corners (the 5th corner is a result of the antenna cut-out) * 2 magnets/corner = 10 magnets total required
   * Magnet Pocket with tolerances: 6.3 mm diameter x 2 mm deep  blind cylindrical pocket with flat bottom
   * If encasing magnets:  Requires you to manually configure the slicer to pause printer once pocket is fully printed, then manually place magnets during print pause ensuring consistent polarity and, once all magnets are placed, restart print to fully encapsulate magnets within the enclosure shell.
   * If you choose to fully expose one side of the magnets on the bottom face of the enclosure as I ended up doing, you need to make sure supports are enabled and check sliced model to confirm supports are printing.  Once the print is complete, remove support material and super-glue magnets into base, ensuring consistent magnet polarity. 
  


### Model Export

Once the enclosure model was complete, I had four bodies to export for print:
1. Top Enclosure
2. Logo 
3. Display Clip
4. Base Enclosure

Parts 1 and 2 (Top Enclosure and Logo) effectively comprise the top enclosure and are intended to be printed together as part of a manual multi-colour hack so that the logo can be printed in a contrasting colour on my single filament Mk3s+ printer - see [here](https://github.com/cwgstreet/cloudSmoker/wiki/3D-Printing).

Prior to export, the following QC steps were taken on each part body
  1) Part Workbench / Part / Check Geometry - ensure that zero errors are reported before continuing.  If errors are reported, which is common due to fillet and chamfer issues, go back and fix errors before proceeding
  2) Part Workbench / Part /  Copy / Simple Copy
  3) Part Workbench / Part /  Copy / Refine Shape

The refined shape copies were then exported for printing and retention in the Repository ~enclosure/Print Files section.  If you change or customise the model, it is recommended that you repeat these QC steps, particularly the critical step of checking the model geometry to avoid exporting a model with manifold errors that may fail to print correctly.  Fillets and chamfers are the most common source of manifold errors so if Check Geometry reveals errors, you may need to tweak settings or remove these finish features entirely.

### Test Prints

With a good, well-maintained printer - **and no model or component changes** -  you may get lucky and find that the model prints perfectly straight from the repository.  More likely, you may have to print it a few times to achieve success; each time tweaking problem areas.  Despite careful CAD modelling, I had to print it three times to get to my final version:

#### Print Iterations
1) Test Print 1
2) Test Print 2
     * changed antenna notch dimensions as may initially modelled antenna component was dimensionally incorrect and the antenna did not lie flat onto the top case once folded
     * magnetic base too weak so went from 0.6mm to 0.4mm (minimum two layers) magnet_to_face_setting_depth
     * adjusted snap-lock parameters as first attempt failed to snap-lock
3) Test Print 3 (final version)
     * added dual snap lock catch / receptacles on each side and tweaked parameters further to achieve a stronger snap-lock fit
     * added a "splodge tool" pry bar notch to assist snap-lock dis-assembly
     * tweaked RP-SMP cable guides both locations and adding a second guide pin so cable threads between them.
