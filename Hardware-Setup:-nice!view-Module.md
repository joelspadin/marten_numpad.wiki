To build the nice!view display module, you will need:

| Part | Qty. | Description |
|------|------|-------------|
| nice!view | 1 | [Typeractive store](https://typeractive.xyz/products/nice-view) |
| PCB | 1 | (TODO: link to files) |
| Display holder | 1 | 3D printed |
| Mounting clip | 1 | 3D printed |
| V-shaped clip | 1 | 3D printed |
| 1-1.5 mm acrylic sheet | 1 | Laser cut and engraved |
| Mill-Max 821-22-005-10-001101 | 1 | Strip of 5 pogo pins |
| Molex 505110-0692 | 1 | FPC connector |
| Moled 15018-0057 | 1 | FPC cable, 102 mm length |
| M2 x 8 mm screw | 1 | 8 mm length, <= 3.5 mm head diameter |
| M2 hex nut | 2 | <= 6 mm diameter, <= 1.6 mm thickness |
| Kapton or other, thin, insulating tape | | Needed if using a metal switch plate to prevent the PCB from shorting against it. |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| Screwdriver | With bit compatible with your M2 screws |
| Hex socket | Sized to match your M2 hex nuts |
| Soldering iron, hot plate, or reflow oven | |
| Acrylic paint | Optional: used to color the margins around the display |
| CA glue (super glue) or epoxy | Used to adhere the acrylic plate to the display holder. |
| Masking tape | Optional: used to prevent paint/glue from getting on the outside surfaces of the acrylic |
| Toothpick | Optional: for applying and removing excess glue |
| Clamps with soft tips | Optional: for holding acrylic on while the glue cures |

# 3D Printing

## Display Holder

Print in any rigid material with the top side down. There are two bridge sections which need supports. For best results, use a 0.1 mm layer height.

TODO: link to file

TODO: picture of print orientation and supports

Supports near the slot for a screw may be difficult to remove. Using a screwdriver with a bit smaller than the slot, pushing from the top of the slot will help to separate the support material inside the slot.

## Display Mount

Print in any rigid material with the bottom side down.

TODO: link to file

TODO: picture of print orientation and supports

## V-shaped clip

Print in a somewhat flexible material (PLA, PETG, etc.) with the side with the tab facing down. Depending on your printer's capabilities, you may need a brim.

TODO: link to file

TODO: picture of print orientation and supports

# Acrylic Cover

Use a laser cutter to cut the display cover out of a 1-1.5 mm thick sheet of clear acrylic. 1 mm will be slightly recessed into the case, while 1.5 mm may stick out a couple tenths of a millimeter above the top of the case depending on tolerances.

For a cleaner look, you can also laser engrave the margins around the display and paint it the same color as the case. If the parts come with an adhesive backing paper, do not remove it yet to protect the part during assembly.

TODO: link to DXF/SVG files.

I used [Ponoko](https://www.ponoko.com/) to cut my parts. Use the .svg file and make sure the red area is set to "area engraving" and the black area is set to "cutting".

<img height="500" alt="image" src="https://github.com/user-attachments/assets/cfde39d6-eb22-433d-9c7e-2f70dca53432" />

If you laser engraved the part and you want the margin around the display to be a different color than a rough white, paint the area that was engraved using acrylic paint (or any other paint that bonds well to acrylic). Depending on the type of backing paper used, you may want to add an additional layer of masking tape over the unengraved area, as paint may bleed through thinner paper.

Getting the paint to fill in the rough engraved surface may be difficult. For the first layer of paint, make sure to rub it in to the surface, or it will still appear rough and white from the other side. You may need to dilute the paint or use ink (such as a sharpie pen) for the first layer.

TODO: picture of area to paint

Next, glue the acrylic to the top of the display holder:

1. If you did not laser engrave the margins around the display, remove the adhesive paper backing from the bottom of the acrylic. You may also want to mask the bottom to protect it from glue overflow. Cut a piece of masking tape the same size as the rectangular hole in the top of the display holder, then place it adhesive side up into the hole, place the acrylic on top, and stick the tape to the acrylic.

    (TODO: picture of area to mask)

2. Apply a thin layer of glue/epoxy to the top of the display holder. You can place a small drop of glue on a toothpick and use that to apply the glue.

    (TODO: picture of area to glue)

3. Orient the acrylic engraved side down, align it with the display holder, and press it onto the glue. Center it on the display holder, remove any excess glue around the sides, and hold or clamp it in place until the glue cures.
4. Once the glue cures, you can remove the masking tape and/or adhesive paper packing from both sides of the acrylic. Peeling the paper on the inside may be difficult, but I was able to do it by using a toothpick and starting at a corner.

# PCB Assembly

1. Place the pogo pin strip on the top side of the PCB, then solder it from the bottom. Try to make sure it is centered in the holes in the PCB and at a right angle to the PCB. (Positioning this correctly may be easier with paste and a reflow oven.)

   (TODO: add pictures)

2. Solder the FPC connector to the bottom side of the PCB.

   (TODO: add pictures)

# Display Module Assembly

1. Slide an M2 x 8 mm screw through the slot in the bottom of the display holder, with the screw head on the inside of the display holder. Pull it down into the circular recess.

   (TODO: add pictures)

2. Orient the PCB so the pogo pins are facing up. Slide the notched end of the PCB through the two clips on the display holder at a slight angle so the pogo pins don't hit anything. Once it is fully inserted, lay it flat against the display holder, making sure the screw fits through the hole in the PCB.

   (TODO: add pictures)

3. Thread a hex nut onto the screw, but don't fully tighten it yet. Allow the PCB to fall down slightly so there is a gap between the pogo pins and the underside of the display holder.

   (TODO: add pictures)

4. Orient the nice!view so that the display is towards the rectangular hole in the display holder. From the open end of the display holder, slide the nice!view solder pad side first into the display holder until the solder pads on the nice!view line up with the pogo pins.

   (TODO: add pictures)

5. Push the PCB up so the pogo pins latch onto the nice!view, then tighten the hex nut to secure it together. You will not have access to the screw head, so you may need to hold onto the screw threads to keep it from turning while you tighten the nut.

   (TODO: add pictures)

6. Orient the V-shaped clip so the small notch on the bottom is towards the center of the display holder, then wedge it into the area between the nice!view and the PCB.

   (TODO: add pictures)

# Mounting the Display Module

Complete steps 1-13 of the [numpad assembly instructions](https://github.com/joelspadin/marten_numpad/wiki/Hardware-Setup#assembly) first.

1. You will need access to the bottom of the switch plate. Remove the case bottom, switches, and PCB if those are installed.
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

Return to step 14 of the [numpad assembly instructions](https://github.com/joelspadin/marten_numpad/wiki/Hardware-Setup#assembly).

# Disassembly

Once assembled, the nice!view is held into the display module by the pogo pins and cannot easily be pulled back out the way it was inserted. If you need to remove it:

1. Remove the outer hex nut and mounting clip, then remove the display module from the plate.
2. Remove the V-shaped clip from the end.
3. Loosen the second hex nut and allow the PCB to fall down so the pogo pins aren't locked into the nice!view.
4. If the nice!view does not easily come free yet, there is a small hole on the side of the display module opposite where the V-shaped clip was. Use a toothpick or similar tool to push the nice!view sideways until you can pull it the rest of the way out.