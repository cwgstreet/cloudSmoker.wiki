# Enclosure Design

The custom enclosure was designed using FreeCAD v1.1.1 for 3D printing by my Prusa Mk3s+ printer.   

An MCAD design process was followed where each component (pcb, thermistor jacks, rotary encoder, round GCA901 display, antenna and SMP-PR coax cable) were first individually modelled to allow geometry to be projected onto the enclosure for accurate cutouts and also to ensure component clearances.  This level of modelling detail also helped with minimising the enclosure size.

## Design Features

* Filament: PTEG for heat stability, strength and flexibility
* Shell thickness: 3mm
* Snapfit top and bottom enclosure shells
* Brass heatset insert nuts for PCB standoffs and display clip
* Mounting options:  
    * Magnetic Base - adhere to non-heated metallic surfaces like pellet hopper 
    * Lanyard Loop - suspend cloudSmoker2 off grill handles, etc.

## FreeCad Design Approach
A parametric design approach was taken to facilitate future model changes using VarSets.


#### Magnetic Base
   * fully encased magnet in base (pockets) 
   * neodymium magnets: 3mm diameter x 2mm thick (nominal); 2.95mm x 1.65mm actual (calipers)
   * Magnet Pocket 3.15 mm diameter x 1.75 mm deep  blind cylindrical pocket; flat bottom with 0.2-0.3mm chamfer on top edge to make magnet placement easier; pocket begins 0.8mm from bottom (outer face)
   * Use slicer settings to pause printer once pocket is fully printed, mnually place magnets and resume to encapsulate
   * number magnets / layout pattern tbc
   * Corner layout pattern example (dual magnets closely spaced together to increase strength)
