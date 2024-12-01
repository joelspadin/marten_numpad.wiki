# Numpad

To build a Marten Numpad, you will need the following hardware:

| Part | Qty. | Description |
|------|------|-------------|
| Assembled PCB | 1 | (TODO: link to files and ordering info) |
| J-Link debug probe | 1 | Required to flash the PCB if you did not get a bootloader flashed by the factory |
| Tag-Connect TC2030 cable | 1 | [Select a cable](https://www.tag-connect.com/product-category/products/cables/6-pin-target) that is compatible with your debug probe. Select the "no legs" (NL) version. |
| MX switch | 18-22 | |
| Plate | 1 | ~1.5 mm thick (TODO: link to file and ordering info) |
| Case top | 1 | 3D printed (TODO: link to file) |
| Case bottom | 1 | 3D printed (TODO: link to file) |
| M2 heat set insert | 6 | ~3.6 mm diameter, 3 mm thick. I used [these from CNC Kitchen](https://cnckitchen.store/products/heat-set-insert-m2-x-3-100-pieces). |
| M2 x 4 mm screw | 6 | 4 mm length, <= 3.5 mm head diameter |
| 1/4" x 1/8" x 1/16" magnet | 10 | Rectangular neodymium magnets |
| 6 mm bumpon | 4 | |
| Li-ion or LiPo battery | 1 | Optional: see battery notes below |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| J-Link debug probe | Required to flash the PCB if you did not get a bootloader flashed by the factory |
| Tag-Connect TC2030-*-NL cable | [Select a cable](https://www.tag-connect.com/product-category/products/cables/6-pin-target) that is compatible with your debug probe. |
| Screwdriver | With tip compatible with your M2 screws |
| CA glue (super glue) | For attaching magnets |
| Masking tape | For protecting the rest of the case from glue |
| Disposable gloves | For protecting your hands from glue |
| Toothpick (or other non-ferrous tool) | For adjusting magnet positions and removing excess glue |
| Soldering iron | For installing heat set inserts |
| Soldering iron tip for M2 insert | For installing heat set inserts. [CNC Kitchen sells tips for various irons](https://cnckitchen.store/collections/soldering-tips-and-sets). |
| Kapton tape | Used to protect case when installing heat set inserts |

The PCB cannot be soldered by hand, so I will not include a parts list or instructions for assembling it here.

To use the keyboard wirelessly, you must use a 3.7 V Lithium-ion or LiPo battery. There are two connectors on the PCB for different types of batteries:

* The bottom connector fits a Nintendo Switch Joy-Con battery.
* The top connector is a 2-pin JST SH connector. **Take note of the polarity!** I matched this to Nordic's nPM1300 evaluation kit, but there is no standard polarity for batteries with this connector.
    * If you get a battery with the wrong polarity, you can use a small screwdriver to remove each pin from the connector and swap the order, taking care not to allow the two pins to touch.

## Flash Firmware

TODO

## Numpad Assembly

1. Place two heat set inserts into the holes on the case bottom and use the soldering iron set to low heat to press them in.

   (TODO: add pictures)
2. Place a couple layers of Kapton tape on the case top around the four holes for the heat set inserts. The soldering iron *will* come into contact with the walls here, so this is necessary to prevent melting the case.

   (TODO: add pictures)
3. Place four heat set inserts into the holes on the case top and use the soldering iron set to low heat to press them in.

   (TODO: add pictures)
4. You will probably get some glue residue on the case during the next step, so use masking tape to protect the outside surfaces of the case. You will almost certainly get glue on your fingers as well, so put on gloves.
5. Place a drop of glue in one of the rectangular holes on the case bottom and insert a magnet into it. Repeat for the other four holes, making sure that all the magnets' poles are oriented in the same direction. Use a non-ferrous object such as a toothpick to wipe away any excess glue. Wait for the glue to cure.

   (TODO: add pictures)
8. Repeat for the five rectangular holes on the case top, making sure that all the magnets' poles are oriented so that they attract the case bottom. Wait for the glue to cure.

   (TODO: add pictures)

9. Place the power button into the slot in the case bottom and use two M2 screws to attach it. Before tightening the screws, make sure the button is centered and moves freely when pressed from the bottom.

   (TODO: add pictures)

10. Place the plate into the case top and use four M2 screws to attach it.

   (TODO: add pictures)

11. Attach the four bumpons to the circular slots on the bottom of the case bottom.

   (TODO: add pictures)

12. If you want to add an [encoder](#encoder-module) or [display](#display-module-niceview), pause here and attach the module(s) to the plate before continuing.

12. Place the PCB below the plate and insert MX switches through the plate and into the PCB. Either place the PCB on a hard surface or support the hot swap sockets from below with your hand while doing this.

   (TODO: add pictures)

13. If using a battery, attach it to the PCB.

14. Put the case top and bottom together. Make sure the battery sits in the battery compartment at the back of the case bottom.

   (TODO: add pictures)

# Encoder Module

The PCB supports [SKYLOONG keyboard knobs](https://skyloongtech.com/skyloong-keyboard-knobs/), but for a higher quality feel (and slightly taller knob), you can build your own module that uses an EC11 encoder. To build the encoder module, you will need:

| Part | Qty. | Description |
|------|------|-------------|
| PCB | 1 | (TODO: link to files) |
| EC11 encoder | 1 | Bourns PEC11L-4115F-S0020 is the best part I've found for this. |
| Würth 9774005243R | 1 | PCB mount threaded spacer |
| Mill-Max 811-22-002-30-004101 | 2 | Pogo pins |
| Texas Instruments TPD1E10B06DYAR | 3 | Optional: adds some ESD protection |
| Kapton or other insulating tape | | Prevents the PCB from shorting against the switch plate |
| M2 x ?? screw | 1 | TODO |
| TODO: mounting hardware | | TODO |

You will also need the following tools:

| Tool | Description |
|------|-------------|
| Screwdriver | With tip compatible with your M2 screws |
| Flush cutters | For cutting the encoder legs short |
| Soldering iron or hot plate | Fine tip recommended if using a soldering iron |
| Pogo pin positioning jig | 3D printed (TODO: link to file), makes using a soldering iron much easier |

## Encoder Assembly

1. Solder the Würth spacer and (optional) ESD protection diodes to the PCB.

   (TODO: add pictures)
2. Wait for the PCB to cool.
3. Place the pogo pins onto the PCB, then place the positioning jig over top and secure it with an M2 screw.

   (TODO: add pictures)

4. Solder the two exposed pogo pin pads.
5. Remove the jig and solder the remaining two pads.
6. Place the EC11 encoder onto the top of the PCB and note how far each of the pin legs extends past the bottom of the PCB.
7. Remove the encoder and cut each of the pin legs short enough that they do not extend past the bottom of the PCB. **Do not cut the two large mounting pins!**

   (TODO: add pictures)

8. Solder the encoder to the top of the PCB. Use the top side pads when soldering the five signal pins.
9. Cover the bottom side pads of the five signal pins with tape.

   (TODO: add pictures)

10. TODO: mounting steps

# Display Module: nice!view

TODO

# Display Module: OLED

TODO