# Enclosure Design

The custom enclosure was designed using FreeCad v1.1.3 for 3D printing on my Prusa Mk3s+ printer.   

An MCAD (mechanical CAD) design process was followed where each component (pcb, thermistor jacks, rotary encoder, round GC9A01 TFT display, 2.4 Mhz folding antenna and SMP-PR coax cable) were first individually modelled to allow geometry to be projected onto the enclosure for accurate cutouts and also to ensure component fits / clearances.  This level of modelling detail also greatly helped with minimising the enclosure size.

## Design Features

* Filament: PTEG for heat stability, strength and flexibility
* Shell thickness: 3mm
* Snapfit top and bottom enclosure shells
* Brass heatset insert nuts for PCB standoff and display clip fasteners
* Mounting options:  
    * Magnetic Base - adhere to non-heated metallic surfaces like pellet hopper 
    * Lanyard Loop - suspend cloudSmoker2 off grill handles, etc.
* Multi-colour logo integrated into enclosure top and text embossing for jacks 

## FreeCad Design 

### Overview

My FreeCad modelling predominantly uses the Part Design workbench workflow.  As much as possible I followed a best practice modelling workflows to make the model as robust as possible and particularly to avoid the Topological Naming Problem (TNP) which can easily break models during subsequent editing and future customisation.  For example, I avoided referencing sketches to earlier model feature faces, preferring to use Attachment Offsets instead, where possible linked to VarSet dimensions.  This should improve model robustness and better facilitate future customisation although major edits will still likely cause TNP errors that will have to be resolved.

I took a parametric design approach, using FreeCad's VarSet feature, to better facilitate future model changes.  A VarSet is a dedicated object in FreeCad that stores custom user-defined parameters to drive parametric models directly from the project tree. Not only does this make model dimensions more explicit, this should facilitate tweaking of the model dimensions and tolerances to suit other 3D printers.  

Finally, I delayed adding small scale chamfers and fillet features to the end of the modelling process as these features commonly break models if added early.  If you want to customise the enclosure model beyond tweaking the VarSet dimensions, it may be a good idea to delete the chamfer / fillet features first, make your customisations and then add these features back in at the end.


### Model Features

#### Antenna Cutout

#### Lid to Base Snapfit 

#### SMP-RP coax cable guides

#### Display capture and retention

#### cloudSmoker2 logo


#### Magnetic Base
   * fully encased magnet in base (pockets) 
   * neodymium magnets: 3mm diameter x 2mm thick (nominal); 2.95mm x 1.65mm actual (calipers)
   * Magnet Pocket 3.15 mm diameter x 1.75 mm deep  blind cylindrical pocket; flat bottom with 0.2-0.3mm chamfer on top edge to make magnet placement easier; pocket begins 0.8mm from bottom (outer face)
   * Use slicer settings to pause printer once pocket is fully printed, mnually place magnets and resume to encapsulate
   * number magnets / layout pattern tbc
   * Corner layout pattern example (dual magnets closely spaced together to increase strength)



### Model Export

Once the enclosure model was complete, I had four bodies that required exporting and printing:
1. Top Enclosure
2. Logo
3. Display Clip
4. Base Enclosure

Parts 1 and 2 (Top Enclosure and Logo) are printed together as part of a manual multi-colour hack so that the logo can be printed in a contrasting colour on my single filament Mk3s+ printer - see [here](https://github.com/cwgstreet/cloudSmoker/wiki/V2-3D_printing).

Prior to export, the following QC steps were taken on each part body
  * Part Workbench / Part / Check Geometry - ensure that zero errors are reported before continuing.  If errors are reported, which is common for fillet and chamfer issues, go back and fix before proceeding
  * Part Workbench / Part /  Copy / Simple Copy
  * Part Workbench / Part /  Copy / Refine Shape

The refined shape copies were then exported for printing and retention in the Repository.
