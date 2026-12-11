# Ordering and Assembly

This page covers ordering the cloudSmoker2 PCB from JLCPCB, with or without assembly. It assumes you're working from the Ver2f design. Check that the files you order are for revision 2f before you upload them.

## Board specification

* **Revision:** Ver2f, designed in KiCad 9.0.9.
* **Layers:** four.
* **Thickness:** 1.6 mm.
* **Assembly:** surface-mount parts are placed by JLCPCB. Some headers are not, and you solder them yourself. See [Parts that aren't placed by JLCPCB](#parts-that-arent-placed-by-jlcpcb).

Use the default JLCPCB options for everything not listed above, unless you have a reason to change them.

## Files you need

Export these from KiCad 9 before you order:

1. **Gerbers** for all four copper layers, the solder mask, the silkscreen and the board outline, with the drill files.
2. **Bill of materials (BOM).** This is the `bom.csv` from the repository. It lists each part with its LCSC part number, which JLCPCB uses to match parts. I used KiCad's **JLCImport** plug-in to import the EasyEDA (JLCPCB / LCSC) footprint and part number data into my KiCad project.
3. **Component placement file (CPL).** This gives each part's position and rotation. Export it from KiCad's position file tool for both sides of the board.

I highly recommend KiCad's **JLCPCB Fabrication Toolkit** plug-in. It makes generating the JLCPCB files quick and easy.

Before you upload, open the Gerbers in a viewer and check that the outline, the holes and the silkscreen look right.

## Ordering on JLCPCB

1. Go to [JLCPCB](https://jlcpcb.com/) and start a new PCB order.
2. Upload the Gerber zip. Set the layer count to four and the thickness to 1.6 mm.
3. Choose PCB assembly. Upload the BOM and the CPL.
4. Check the placement preview. Look at the orientation of the polarised parts: the ESP32-C3 module, the diodes and the LEDs, and the BSS138 transistors. JLCPCB can flip or rotate a part if its orientation doesn't match its footprint, so compare the preview with the board.
5. Check the part list. Every part should match its LCSC number. If a part is out of stock, JLCPCB will suggest a replacement. Check the replacement before you accept it.
6. Place the order.

## Parts that aren't placed by JLCPCB

Some parts are marked do-not-populate (DNP) on the schematic. JLCPCB doesn't place them, so you solder them after the boards arrive. The schematic marks the JST-XH headers for the encoder and the display as DNP.

These connect off-board through those headers:

* **Rotary encoder** (EC11-based module), on a 5-pin JST-XH header.
* **Display** (GC9A01 round TFT), on two 4-pin JST-XH headers.
* **Probe jacks** (Same Sky MJ1-2502), panel mounted in the enclosure and wired to the JST-XH thermistor headers at the bottom edge of the board.
* **External Wi-Fi antenna**, through a U.FL to RP-SMA cable.

See [Assembly](Assembly) for the soldering steps, including the header table in step 5.

The board has test points on both the top and bottom layers, plus fiducials and mounting holes that are placed manually. Leave them as they are. The board also has a UART header. It's unused in normal operation but available for debugging.

## Options

Choose full assembly if you want JLCPCB to place every BOM part. Choose the bare board, with the parts sourced and placed by hand, if you're building in small numbers or want to solder everything yourself. For the bare board, you'll need every part in the BOM, including the 0603 passives and the surface-mount ICs, plus a solder paste stencil for placing them.

Most of the BOM uses JLCPCB Basic parts, and the rest use preferred extended parts, which carry no extra assembly fee. Check the part type on the order page before you confirm, since availability and classification, and therefore cost, change over time.

## When the boards arrive

1. Check the boards against the revision. Look for the Ver2f silkscreen before you do anything else.
2. Check the solder joints under the ESP32-C3 module, the regulator and the USB-C connector with a magnifier.
3. Check the power rails with the procedure in [PCB Bring-Up](PCB-Bring-Up). Do this before you connect any probes, the display or the encoder.
4. Solder the headers and the antenna connector, as set out in [Assembly](Assembly).

<!-- IMAGE: assembled board, top side -->
<!-- IMAGE: JLCPCB order preview with placement check -->