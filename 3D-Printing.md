# 3D Printing Settings

## Overview

<img align="right" width="350"  src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/8a35bdf7d8cb45599fa66301b9d69fc0da21d485/Images/cloudSmoker2_top_enclosure_multi-colour_print.jpg">


The cloudSmoker2 custom enclosure is designed to be 3D printed using the tools I have available:
* Prusa Mk3s+ 3D Printer
* PTEG Filament (generally Prusament but also lower cost PTEG manufacture in Australia - filament profiles matter so choose carefully and tune as required)
* PrusaSlicer Ver 2.9.6

My printer, although now superseded by various newer models, prints reliably and accurately, from assembly through to now - which is why I am a fan of Prusa gear.  As such, I have not performed any special calibration tests nor modified the printer from the kit version I purchased.  

Print quality and accuracy matter to me so I do pay attention to my slicer settings.  

Print files and settings are available both in the [cloudSmoker2 repository as *.3mf files](https://github.com/cwgstreet/cloudSmoker/tree/main/Enclosure) and will also be shared through the Prusa Printables website once the project is complete.



## Manual Multi-Colour Logo Print — PrusaSlicer 2.9.6 / MK3S+ / Prusament PETG

Unlike modern Prusa, Bamboo and other mainstream multi-filament printers, my older Prusa Mk3s+ printer (without the MMU upgrade) is a single filament / single colour printer.  Regardless, if you are willing to jump through a few setting hoops, this limitation can be overcome in the slicer.  

The following section documents the convoluted process to achieve multi-colour prints with a single nozzle 3D printer like the Prusa Mk3S+.

:warning:  _AI used to summarise and document the multi-colour print workflow (based on an earlier, non-AI, project workflow I had done - see [here](https://www.printables.com/model/805868-rugged-wera-screwdriver-set-case))_


### cloudSmoker2 Top Enclosure Logo



### 1. System Presets (starting point)

| Setting  | Preset |
|----------|--------|
| Printer  | Original Prusa MK3S & MK3S+ — 0.4mm nozzle |
| Print    | 0.20mm **QUALITY** @MK3S |
| Filament | Prusament PETG (default ~250°C nozzle, 85°C bed, all layers) |

The logo part is 0.4mm tall (modelled in FreeCAD) ÷ 0.2mm layer height = **2 layers automatically** — no manual "layer count" setting exists or is needed. Confirm in the sliced Preview that the logo's top surface lands exactly on the layer-2/layer-3 boundary (not partway into layer 3). If it doesn't, fix the pad/pocket depth in FreeCAD to be dead-on 0.400mm — don't try to compensate in the slicer.

### 2. Manual MMU (Virtual Extruder) Setup — one-time printer profile modification

**Printer Settings → General**
- Extruders: `2`
- Single Extruder Multi Material: ✅ enabled

**Printer Settings → Custom G-code → Tool change G-code**

`{if layer_num >= 0}M600 ; change to filament for extruder {next_extruder + 1}{endif}`

(The `{if layer_num >= 0}` guard prevents an unwanted tool-change pause before the print even starts.)

**Printer Settings → Single extruder MM setup**
- Cooling tube position: `10`
- Filament parking position: `0`
- Extra loading distance: `0`

(These changes stop filament retracting into the heatsink and eliminate the blob normally caused in the wipe tower after a change.)

**Print Settings → Multiple Extruders (Wipe tower)**
- Disable the wipe tower entirely, **or** if enabled, disable "Prime all printing extruders."

**Printer Settings → Extruder 1 and Extruder 2 → Retraction when tool is disabled**
- Length: `0` for both

### 3. Model Assembly in PrusaSlicer

1. Import the **base/shell STEP** first.
2. **Rotate it face-down now**, before adding the logo — rotation is applied at the whole-object level, so the logo will inherit it automatically once added.
3. Right-click the object → **Add part** → import the **logo STEP**. This keeps it registered to the shell's coordinate system from CAD.
4. In the object list, assign each part its own extruder: shell → Extruder 1, logo → Extruder 2.
5. Don't rotate or move the logo sub-part individually after this — any further transform should be at the whole-object level so both parts stay registered. Fix any alignment issue back in FreeCAD, not in the slicer.

### 4. Logo Infill (only if needed)

Because the logo is only 2 layers thick, the print preset's normal top/bottom solid layer count almost certainly already prints it fully solid without any override.

**Check first:** slice, scrub the Preview to the logo's two layers, and look for solid coverage with no visible infill lines or gaps.

**Only if you see gaps:**
1. Object list → right-click the **logo part** → **Add settings** → **Infill** → tick **Fill density**.
2. Set it to `100%`.
3. If PrusaSlicer warns that the sparse infill pattern (e.g. gyroid) doesn't support 100%, also tick **Fill pattern** in the same dialog and set it to `Rectilinear` or `Monotonic`.

To remove an override later: hover the setting row under the part in the object tree and click the small revert icon that appears, or right-click the row → Remove.

### 5. Recommended Print Quality Settings

| Setting | Location (PrusaSlicer 2.9.6) | Value | Note |
|---|---|---|---|
| First layer speed | Print Settings → Speed | Slow down from default (e.g. ~15mm/s) | Main lever for edge crispness on the visible logo face |
| Elephant foot compensation | Print Settings → Advanced → Slicing | Leave at Prusa default (0.2mm) | Shrinks only the object's outer perimeter touching the bed; doesn't affect the internal boundary between shell and logo |
| Detect thin walls | Print Settings → Layers and Perimeters | Leave greyed out / off | Classic-perimeter-generator-only feature; Arachne (2.9.6 default) handles thin logo/text detail automatically |
| Disable fan for first X layers | Filament Settings → Cooling | Leave at filament default | Layer 1 is the visible logo/top face, printed bed-side-down — 0% fan protects adhesion on the visible surface |

### 6. Pre-Print Verification

Before committing filament, scrub the sliced Preview and confirm:
- [ ] Exactly the expected number of colour/tool changes appear (2) — check the flags on the vertical layer slider.
- [ ] Logo's top surface aligns cleanly with a layer boundary (no stray partial 3rd layer).
- [ ] Logo region shows solid fill in preview, no infill lines/gaps.
- [ ] Object is oriented face-down on the bed as intended.

### 7. At Print Time

1. Shell + logo layer 1 print (visible face, shared bed layer).  Ensure first layer z-height is optimum.
2. M600 pause/beep for the manual colour change into the logo region.  Make sure to wipe off any blobs or oozing filament as nozzle moves to print after colour change - I just use a paper towel or brass nozzle toothbrush
3. Logo layer 2 (hidden bonding layer) completes.
4. Final M600 manual filament colour change back to shell colour.  Again, make sure nozzle is clear as printer starts up again.
5. Unattended from there.


