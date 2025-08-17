# Numpad

TODO: split this into separate pages for numpad, encoder, and each type of display. It's getting way too long.

To build a Marten Numpad, you will need the following hardware:

| Part | Qty. | Description |
|------|------|-------------|
| Assembled PCB | 1 | (TODO: link to files and ordering info) |
| MX switch | 17-22 | Number of switches required depends on the layout you choose |
| 2U MX stabilizer | 2-3 | Only two stabilizers are required if using both 0 and 00 keys |
| Plate | 1 | ~1.5 mm thick (TODO: link to file and ordering info) |
| Case top | 1 | 3D printed |
| Case bottom | 1 | 3D printed |
| Power button | 1 | 3D printed |
| Battery tray insert | 1 | Optional: 3D printed |
| M2 heat set insert | 6 | ~3.6 mm diameter, 3 mm thick. I used [these from CNC Kitchen](https://cnckitchen.store/products/heat-set-insert-m2-x-3-100-pieces). |
| M2 x 4 mm screw | 6 | 4 mm length, <= 3.5 mm head diameter |
| 1/4" x 1/8" x 1/16" magnet | 10 | Rectangular neodymium magnets |
| 6 mm bumpon | 4 | e.g. 3M SJ5382 |
| Li-ion or LiPo battery | 1 | Optional: see battery notes below |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| J-Link debug probe | Required to flash the PCB if you did not get a bootloader flashed by the factory |
| Tag-Connect TC2030-*-NL cable | [Select a cable](https://www.tag-connect.com/product-category/products/cables/6-pin-target) that is compatible with your debug probe. |
| Screwdriver | With bit compatible with your M2 screws |
| CA glue (super glue) or epoxy | For attaching magnets |
| Masking tape | For protecting the rest of the case from glue |
| Disposable gloves | For protecting your hands from glue |
| Toothpick (or other non-ferrous tool) | For adjusting magnet positions and removing excess glue |
| Soldering iron | For installing heat set inserts |
| Soldering iron tip for M2 insert | For installing heat set inserts. [CNC Kitchen sells tips for various irons](https://cnckitchen.store/collections/soldering-tips-and-sets). |
| Kapton tape | Used to protect the case when installing heat set inserts |
| Double-sided tape | Optional: for holding in the battery tray insert |

The PCB cannot be soldered by hand without a hot plate or oven, so I will not include a parts list or instructions for assembling it here. See the (TODO: page on PCB assembly) page for information on the PCB.

### Battery Selection

To use the keyboard wirelessly, you must use a 3.7 V Lithium-ion or LiPo battery. There are two connectors on the PCB for different types of batteries. 

**⚠️ Do not use both connectors at the same time! ⚠️**

- The bottom connector fits a Nintendo Switch Joy-Con battery.
    - Note: the Switch 2 uses a different battery which is *not* compatible.
- The top connector is a 2-pin JST SH connector. **Take note of the polarity!** I matched this to Nordic's nPM1300 evaluation kit, but there is no standard polarity for batteries with this connector.
    - If you get a battery with the wrong polarity, you can use a small screwdriver to remove each pin from the connector and swap the order, taking care not to allow the two pins to touch.

## Flash Firmware

See [Firmware Setup](../Firmware-Setup) for instructions on flashing the bootloader and firmware. (This can still be done once the numpad is assembled.)

## Numpad 3D Printing

### Case Top

Print in any rigid material with the top side down.

TODO: link to file

TODO: picture of print orientation

### Case Bottom

Print in any rigid material with the bottom side down. No supports are necessary.

TODO: link to file

TODO: picture of print orientation

### Power Button

Print in a somewhat flexible material (PLA, PETG, etc.) with the side with the tab down. Depending on your printer's capabilities, you may need a brim and/or supports for the screw holes.

TODO: link to file

TODO: picture of print orientation

### Battery Tray Insert

If you are using a Nintendo Switch battery, the battery will be able to slide around in the battery tray. You can add this piece to hold it in place.

For best results, print in a soft material such as TPU to dampen the noise of the battery and insert moving around (or use an adhesive to hold things in place). Print with the bottom side down.

TODO: link to file

TODO: picture of print orientation

## Numpad Assembly

TODO: add a diagram with top/bottom/NSEW indicators and use those terms throughout the instructions.

1. Place two heat set inserts into the holes on the case bottom and use the soldering iron set to low heat to press them in. Stop when they are flush with the plastic.

   (TODO: add pictures)

2. Place a couple layers of Kapton tape on the case top around the four holes for the heat set inserts. The soldering iron *will* come into contact with the walls here, so this is necessary to prevent melting the case.

   (TODO: add pictures)

3. Place four heat set inserts into the holes on the case top and use the soldering iron set to low heat to press them in. Stop when they are flush with the plastic.

   (TODO: add pictures)

4. You will probably get some glue residue on the case during the next step, so use masking tape to protect the outside surfaces of the case. You will almost certainly get glue on your fingers as well, so put on gloves.
5. Place a drop of glue in one of the rectangular holes on the case bottom and insert a magnet into it. Repeat for the other four holes, making sure that all the magnets' poles are oriented in the same direction. Use a non-ferrous object such as a toothpick to wipe away any excess glue. Wait for the glue to cure.

   (TODO: add pictures)

8. Repeat for the five rectangular holes on the case top, making sure that all the magnets' poles are oriented so that they attract the case bottom. Wait for the glue to cure.

   (TODO: add pictures)

9. Place the power button into the slot in the case bottom, aligning the two circular holes with the heat set inserts. Use two M2 x 4 mm screws to attach it. Before tightening the screws, adjust the position of the button so it is centered and moves freely when pressed from the bottom.

   (TODO: add pictures)

10. Place the plate into the case top in the orientation shown below. Use four M2 x 4 mm screws to attach it.

   (TODO: add pictures)

11. Attach the four bumpons to the circular indents on the bottom of the case bottom.

    (TODO: add pictures)

12. If you are using the battery tray insert, place this into the battery tray at the back of the case bottom. You can use double-sided tape between the case and insert to hold it in place.

    (TODO: add pictures)

13. If you want to add an [encoder](#encoder-module) or [display](#display-module-niceview), pause here and attach the module(s) to the plate before continuing.

14. Place the PCB below the plate and insert MX switches through the plate and into the PCB. Support the hot swap sockets from below with your hand while doing this.

   (TODO: add pictures)

15. If using a display module, open the latch on the FPC connector marked "display", then place the free end of FPC cable into the connector with the metal contact side towards the PCB. Close the latch.

16. If using a battery, attach it to the PCB using one of the two connectors marked "battery".

17. Put the case top and bottom together. Make sure the battery sits in the battery tray at the back of the case bottom.

   (TODO: add pictures)

# Encoder Module

The PCB supports up to two [SKYLOONG keyboard knobs](https://skyloongtech.com/skyloong-keyboard-knobs/), one in each of the top-left and top-right corners. 

For a higher quality feel (and slightly taller knob), you can build your own module that uses an EC11 encoder. To build the encoder module, you will need:

| Part | Qty. | Description |
|------|------|-------------|
| PCB | 1 | (TODO: link to files) |
| Top cover | 1 | 3D printed |
| Mounting clip | 1 | 3D printed |
| EC11 encoder | 1 | Bourns PEC11L-4115F-S0020 is the best part I've found for this. |
| Encoder knob | 1 | [GMMK Pro knobs](https://www.gloriousgaming.com/products/gmmk-pro-keyboard-rotary-knob) work well with the above encoder |
| Würth 9774005243R | 1 | PCB mount threaded spacer |
| Mill-Max 811-22-002-30-004101 | 2 | Pogo pins |
| Texas Instruments TPD1E10B06DYAR | 3 | Optional: adds some ESD protection |
| Kapton or other insulating tape | | Needed if using a metal switch plate to prevent the PCB from shorting against it. |
| M2 x 4 mm screw | 1 | 4 mm length, <= 3.5 mm head diameter |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| Screwdriver | With bit compatible with your M2 screws |
| Flush cutters | For cutting the encoder legs short |
| Soldering iron, hot plate, or reflow oven | Fine tip recommended. A Soldering iron is required for one component. |
| Pogo pin positioning jig | 3D printed, makes using a soldering iron much easier |

## Encoder 3D Printing

### Encoder Top Cover

Print in any material with the top side down.

TODO: link to file

TODO: picture of print orientation

### Encoder Mounting Clip

Print in any rigid material with the bottom side down.

TODO: link to file

TODO: picture of print orientation

### Encoder Soldering Jig 

Print in any rigid material with the bottom side down. Materials that can withstand higher temperatures (PETG, etc.) are recommended.

TODO: link to file

TODO: picture of print orientation

## Encoder PCB Assembly

If you choose to use a PCB assembly service, have them only assemble the bottom side. The top side requires modifying the encoder before soldering it. Jump to [Encoder Soldering](#encoder-soldering).

If you have a hot plate or reflow oven, start from [Hot Plate or Reflow Oven](#hot-plate-or-reflow-oven).

If you are using only a soldering iron, start from [Hand Soldering](#hand-soldering).

### Hot Plate or Reflow Oven

1. Paste all the bottom side pads.
2. Place the Würth threaded spacer and (optional) ESD protection diodes in the center.
3. Place the two pairs of pogo pins on the sides.
4. Solder the PCB.

Jump to [Encoder Soldering](#encoder-soldering).

### Hand Soldering

1. Solder the Würth threaded spacer and (optional) ESD protection diodes to the PCB.

   (TODO: add pictures)

2. Wait for the PCB to cool.
3. Place the two pairs of pogo pins onto the PCB, then place the positioning jig over top and secure it with an M2 screw.

   (TODO: add pictures)

4. Solder the two exposed pogo pin pads.
5. Unscrew and remove the jig.
6. Solder the remaining two pogo pin pads.

Continue to [Encoder Soldering](#encoder-soldering).

### Encoder Soldering

1. Place the EC11 encoder onto the top of the PCB and note how far each of the five, smaller pin legs extend past the bottom of the PCB.
2. Remove the encoder and cut each of the pins short enough that they do not extend past the bottom of the PCB. **Do not cut the two large mounting pins!**

   (TODO: add pictures)

3. Solder the encoder to the top of the PCB. Use the top side pads when soldering the five signal pins so the bottom side of the PCB remains flat. You can solder on either side of the mounting pins.
4. If using a metal switch plate, cover the bottom side pads of the five signal pins with Kapton tape.

   (TODO: add pictures)

## Encoder Mounting

1. You will need access to the bottom of the switch plate. Remove the case bottom, switches, and PCB if those are installed.
2. Place the case top and switch plate facing upwards (as if you were typing on it).

   (TODO: add pictures)

3. Orient the encoder module so the encoder shaft is pointing up. Rotate it so the pogo pins are facing the South side of the keyboard, then place it into the top-left or top-right hole in the switch plate. The pogo pins should go through the plate, while the encoder PCB should rest on the switch plate.

   (TODO: add pictures)

4. Flip everything over so you can access the bottom of the switch plate.
5. Orient the mounting clip so the beveled side is towards you. Place it over the bottom of the encoder module. The circular hole in the center of the clip should line up with the screw threads on the encoder PCB, and the pogo pins should fit through the two rectangular holes.

   (TODO: add pictures)

6. Align the mounting clip so it slots into the switch plate. The encoder module and mounting clip should no longer be able to move horizontally or vertically.
7. Attach the mounting clip to the encoder module using an M2 x 4 mm screw through the center hole. Stop tightening once you feel some resistance. Over tightening this screw may damage the PCB.

   (TODO: add pictures)

8. Flip everything back over to access the top side.
9. Orient the top cover so the flat side is facing up. Place it over the encoder shaft and rotate it so it is flush with the three walls of the case (one side is slightly shorter so it won't interfere with the adjacent key cap). Press it down until the top is flush with the top of the case.

   (TODO: add pictures)

10. Press the knob onto the encoder shaft. If using a knob with a set screw, rotate the set screw to align with the flat side of the encoder shaft and tighten it.

Return to step 12 of the [numpad assembly instructions](#numpad-assembly).

# Display Module: nice!view

To build the nice!view display module, you will need:

| Part | Qty. | Description |
|------|------|-------------|
| nice!view | 1 | [Typeractive store](https://typeractive.xyz/products/nice-view) |
| PCB | 1 | (TODO: link to files) |
| Display holder | 1 | 3D printed (TODO: link to file) |
| Mounting clip | 1 | 3D printed (TODO: link to file) |
| V-shaped clip | 1 | 3D printed (TODO: link to file) |
| 1 mm acrylic sheet | 1 | Laser cut and engraved (TODO: link to file) |
| Mill-Max 821-22-005-10-001101 | 1 | Strip of 5 pogo pins |
| Molex 505110-0692 | 1 | FPC connector |
| Moled 15018-0057 | 1 | FPC cable, 102 mm length |
| M2 x 8 mm screw | 1 | 8 mm length, <= 3.5 mm head diameter |
| M2 hex nut | 2 | <= 6 mm diameter, <= 1.6 mm thickness |
| Kapton or other insulating tape | | Needed if using a metal switch plate to prevent the PCB from shorting against it. |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| Screwdriver | With bit compatible with your M2 screws |
| Hex socket | Sized to match your M2 hex nuts. Optional, but will make tightening the nuts much easier. |
| Soldering iron, hot plate, or reflow oven | |
| Paint or marker | | Optional: used to color the margins around the display |
| CA glue (super glue) or epoxy | | Used to adhere the acrylic plate to the display holder. Gel glue with a brush applicator works well. |
| Masking tape | | Optional: used to prevent paint/glue from getting on the outside surfaces of the acrylic |
| Toothpick | | Optional: for removing excess glue |
| Clamps with soft tips | | Optional: for holding acrylic on while the glue cures |

## Display 3D Printing

### Display Holder

Print in any rigid material with the top side down. There are two bridge sections which need supports. For best results, use a 0.1 mm layer height.

TODO: link to file

TODO: picture of print orientation and supports

### Display Mount

Print in any rigid material with the bottom side down.

TODO: link to file

TODO: picture of print orientation and supports

### V-shaped clip

Print in a somewhat flexible material (PLA, PETG, etc.) with the side with the tab facing down. Depending on your printer's capabilities, you may need a brim.

TODO: link to file

TODO: picture of print orientation and supports

## Acrylic Cover Preparation

Use a laser cutter to cut the display cover out of a 1 mm thick sheet of clear acrylic. For a cleaner look, you can also laser engrave the margins around the display and paint it the same color as the case.

TODO: link to DXF/SVG files.

I used [Ponoko](https://www.ponoko.com/) to cut my parts. (TODO: pictures of Ponoko interface and selecting the regions to cut and engrave)

If you laser engraved the part and you want the margin around the display to be a different color than white, do not remove the adhesive paper backing from it yet. You can use it to prevent getting paint on the area where the display will show through. You may want to add a layer of masking tape over it as well, as using too much paint can cause it to bleed through the paper. Use paint or a marker to color in all the area that was engraved.

TODO: picture of area to paint

Next, glue the acrylic to the top of the display holder:

1. If you did not laser engrave the margins around the display, remove the adhesive paper backing from the bottom of the acrylic. You may also want to mask the bottom to protect it from glue overflow. Cut a piece of masking tape the same size as the rectangular hole in the top of the display holder, then place it adhesive side up into the hole, place the acrylic on top, and stick the tape to the acrylic.

    (TODO: picture of area to mask)

2. Apply a thin layer of glue/epoxy to the top of the display holder. It will spread out under pressure, so you may want to keep it towards the outside edges.

    (TODO: picture of area to glue)

3. Orient the acrylic engraved side down, align it with the display holder, and press it onto the glue. You may want to clamp or tape it in place until the glue cures. Remove any excess glue around the sides.
4. Once the glue cures, you can remove the masking tape and/or adhesive paper packing from both sides of the acrylic.

## Display PCB Assembly

1. Place the pogo pin strip on the top side of the PCB, then solder it from the bottom. Try to make sure it is centered in the holes in the PCB and at a right angle to the PCB. (Positioning this correctly may be easier with paste and a reflow oven.)

   (TODO: add pictures)

2. Solder the FPC connector to the bottom side of the PCB.

   (TODO: add pictures)

## Display Module Assembly

1. Orient the display holder so the rectangular hole for the display is facing down. Orient the PCB so the pogo pins are facing down. Slide the notched end of the PCB through the two clips on the display holder at a slight angle so the pogo pins don't hit anything. Once it is fully inserted, you can lay it flat against the display holder. The circular hole on the PCB should line up with the circular hole on the display holder.

   (TODO: add pictures)

2. From the underside of the assembly, push the M2 x 8 mm screw upwards through the hole, then thread a hex nut onto it but don't fully tighten it yet. Allow the PCB to fall down slightly so there is a gap between the pogo pins and the underside of the display holder.

   (TODO: add pictures)

3. Orient the nice!view so that the display is towards the rectangular hole in the display holder. From the open end of the display holder, slide the nice!view solder pad side first into the display holder until the solder pads line up with the pogo pins.

   (TODO: add pictures)

4. Push the PCB up so the pogo pins latch onto the nice!view, then tighten the hex nut to secure it together. You will not have access to the screw head, so you may need to hold onto the screw threads to keep it from turning while you tighten the nut.

   (TODO: add pictures)

5. Orient the V-shaped clip so the small notch on the bottom is towards the center of the display holder, then wedge it into the area between the nice!view and the PCB.

   (TODO: add pictures)

## Display Mounting

1. You will need access to the underside of the switch plate. Remove the case bottom, switches, and PCB if those are installed.
2. Place the case top and switch plate facing upwards (as if you were typing on it).
3. The display module can replace any pair of adjacent switches except for the ones that use stabilizers, however it will be difficult to route the cable to connect the display if it is not placed in the top-left or top-right corner, so this guide will assume you are using one of those locations. Orient the display module with the screen facing towards you, rotate it so the side with the V-shaped clip and FPC connector is close to the left/right edge of the keyboard instead of the center, and place it on to the switch plate.

   (TODO: add pictures)

4. Flip everything over so you can access the underside of the switch plate.
5. Orient the mounting clip so the beveled side is towards you. Rotate it so the slot in the bottom lines up with the bottoms of the pogo pins, and place it over the screw sticking out of the display module.

   (TODO: add pictures)

6. Align the mounting clip so it slots into the switch plate. The display module and mounting clip should no longer be able to move horizontally or vertically.
7. Secure the mounting clip to the screw with a hex nut.

   (TODO: add pictures)

8. Open the latch on the FPC connector.
9. Place one end of the FPC cable into the connector with the metal contact side towards the PCB. Close the latch. Leave the other end off to the side. You will connect this to the main PCB after installing the switches.

   (TODO: add pictures)

Return to step 12 of the [numpad assembly instructions](#numpad-assembly).

## Display Disassembly

Once assembled, the nice!view is held into the display module by the pogo pins and cannot easily be pulled back out the way it was inserted. If you need to remove it:

1. Remove the outer hex nut and mounting clip, then remove the display module from the plate.
2. Remove the V-shaped clip from the end.
3. Loosen the second hex nut and allow the PCB to fall down so the pogo pins aren't locked into the nice!view.
4. On the side opposite where the V-shaped clip was, there is a small hole. Use a toothpick or similar tool to push the nice!view sideways until you can pull it the rest of the way out.

# Display Module: OLED

TODO