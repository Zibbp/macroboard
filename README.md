# MacroBoard

My first attempt at making a custom Macro Keyboard.

I've had a similar macro keyboard for awhile, it's convenient for audio control and the random keybinding in applications (F13-F24). I've never been satisfied with the proprietary or sketchy software that most cheap Macro Keyboards use. That reason is why I decided to create my own.

## User Guide

The RP2040 is running [qmk-vial](https://get.vial.today/) for simple real-time key configuration. To configure keys visit [https://vial.rocks/](https://vial.rocks/) or download the desktop application from the website. Similar to Via, configuration is done over WebHID.

![vial web editor](.github/images/vial_web_editor.png)

### Boot Loader / Flashing

To access the boot loader (the pico drive) hold down the top right key while plugging the macroboard in.

## Software

Follow the qmk-vial instructions to get started then copy in the [macroboard](macroboard/) directory into the "keyboards" directory. From there you can modify and build.

## Hardware

### Parts List

- 12x MX switches (3-pin)
- 12x Keycaps
- 12x 1N4148 diode
- 1x RP2040-Zero
- 1x Rotary Encoder (with button though the button doesn't actually work in this first design)
- 3D printer for the case

### PCB

I created a simple PCB with a 4x3 matrix, a rotary encoder, and a RP2040-Zero. The PCB has a flaw that I haven't fixed yet, the RP2040 zero ground pin isn't connected to the ground plane, maybe a future fix if I ever do a new revision.

![pcb](.github/images/pcb.png)

#### Assembly

Assembly is straight forward. I soldered the diodes on the back first, then superglue the switches into place so I could flip over and solder the switch pins. Then the RP2040 and finally the rotary encoder.

![pcb assembly](.github/images/pcb_assembly.webp)

![pcb assembly back](.github/images/pcb_assembly_back.webp)

#### 3D Printed Shell

I designed a shell that the PCB press fits into, so no mounting hardware required. It comes in two parts, the top and bottom. The bottom piece is optional though it adds a nice finish. There are 5mm holes on each side of the shell for magnets. This allows the bottom shell to snap to the top shell without any screws.

![full assembly](.github/images/full_assembly.webp)

![full assembly back](.github/images/full_assembly_back.webp)
