To build a Marten Numpad, you will need the following:

| Part | Qty. | Notes |
|------|------|-------|
| Assembled PCB | 1 | (TODO: link to files and ordering info) |
| Plate | 1 | ~1.6 mm thick (TODO: link to file and ordering info) |
| Case top | 1 | 3D printed (TODO: link to file) |
| Case bottom | 1 | 3D printed (TODO: link to file) |
| M2 heat set insert | 4 | ~3.6 mm diameter, 3 mm thick. I used [these from CNC Kitchen](https://cnckitchen.store/products/heat-set-insert-m2-x-3-100-pieces). |
| M2 screw | 4 | 4 mm length, <= 3.5 mm head diameter |
| MX switch | 18-22 | |
| Li-ion or LiPo battery | | Optional: see battery notes below |
| Soldering iron | | For installing heat set inserts |
| Soldering iron tip for M2 insert | | Optional: makes installing heat set inserts much easier. [CNC Kitchen sells tips for various irons](https://cnckitchen.store/collections/soldering-tips-and-sets). |
| Kapton tape | | Optional: used to protect case when installing heat set inserts |

The PCB cannot be soldered by hand, so I will not include a parts list or instructions for assembling it here.

To use the keyboard wirelessly, you will need to attach a battery. You must use a 3.7 V Lithium-ion or LiPo battery. There are two connectors on the PCB for different types of batteries:

* The bottom connector fits a Nintendo Switch Joy-Con battery.
* The top connector is a 2-pin JST SH connector. **Take note of the polarity!** I matched this to Nordic's nPM1300 evaluation kit, but there is no standard polarity for batteries with this connector.
    * If you get a battery with the wrong polarity, you can use a small screwdriver to remove each pin from the connector and swap the order, taking care not to allow the two pins to touch.

TODO: assembly instructions

# Encoder Module

The PCB supports [SKYLOONG keyboard knobs](https://skyloongtech.com/skyloong-keyboard-knobs/), but for a higher quality feel (and slightly taller knob), you can build your own module that uses an EC11 encoder. To build the encoder module, you will need:

| Part | Qty. | Notes |
|------|------|-------|
| PCB | 1 | (TODO: link to files) |
| EC11 encoder | 1 | Bourns PEC11L-4115F-S0020 is the best part I've found for this. |
| Würth 9774005243R | 1 | PCB mount threaded spacer |
| Mill-Max 811-22-002-30-004101 | 2 | Pogo pins |
| Texas Instruments TPD1E10B06DYAR | 3 | Optional: adds some ESD protection |
| Flush cutters | | For cutting the encoder legs short |
| Soldering iron or hot plate | | Fine tip recommended if using a soldering iron |
| Pogo pin positioning jig | | 3D printed (TODO: link to file), makes using a soldering iron much easier |
| TODO: mounting hardware | | TODO |

TODO: assembly instructions

# Display Module: nice!view

TODO

# Display Module: OLED

TODO