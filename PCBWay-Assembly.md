PCBWay gave me a $100 discount on PCBs and assembly in exchange for sharing pictures of the completed boards and my experience ordering them, so here's that. They did not provide me any talking points or restrictions on what I could say.

I ordered five PCBs with assembly. Ordering the PCBs themselves was a little bit confusing, because the site defaults to making you manually enter information about your PCBs first, _then_ uploading Gerber files from which all of that information could be automatically read, but there is a "quick-order PCB" button which switches it to let you upload Gerber files first. After putting the PCBs into their system, adding assembly was quite easy. I simply uploaded a BOM and position file, and then they emailed me to confirm part numbers and prices. After a few rounds of back and forth to find alternate distributors for a couple parts that were out of stock, everything was ready to order.

After they assembled one PCB, they sent me an email to verify the correct orientations of the LEDS and note an issue where I had given the wrong sizes for a couple of capacitors. They were able to replace that with a part with the correct package for the remaining four PCBs.

I am still working through setting up the firmware for all of the devices on the board, so I have not fully verified everything, but I have been able to power up one board and flash firmware to it, so at the very least the USB side of the PMIC and the power and debug pins of the SoC are fully functional. I inspected a couple PCBs with a microscope and found no obvious issues.

Here are some pictures of the board taken with my mediocre phone camera. I'm working on getting my microscope set up with a camera, so I'll probably add some more pictures here later.

![PCB top](https://github.com/user-attachments/assets/1316bb76-c370-4bdd-b0aa-aab4ba23dddc)
![PCB bottom](https://github.com/user-attachments/assets/c7105f83-9e77-4cc6-90bd-76ec7b3f8ecb)
![PCB bottom but with better focus](https://github.com/user-attachments/assets/869af53e-ee5c-421f-92a4-a2dd5f2bdcb1)
