# RP2040 USB Board
Do you also keep making Raspberry Pi Pico cases, attempting to fit usb bridges, and struggling to use wires to input stuff to the pico?
This project solves that. It's a board that can be used for any USB HID-related projects, and even some that don't use USB at all!

Here's a list of all the features:
- an RP2040, the same microcontroller as in a Raspberry Pi Pico.
- A full D-pad for if something requires arrow inputs(e.g. moving the mouse, or pressing wasd with macros I don't know)
- A OLED display, for displaying information and/or games.
- USB-A plug directly on the board, so no need to have a whole cable.

## Getting started

> The hardware is fully untested. I don't recommend buying it yet.

### Step 1: Obtaining the hardware.

I recommend [JLCPCB](https://jlcpcb.com/) for cheap manufacturing of the board. Ensure you select PCBA instead of raw pcb, or you will have a hard time soldering.

Start by importing the gerber file to JLCPCB. Select the following settings:
- Base material: FR-4
- Layers: 2
- Dimensions: 21 * 51 mm
- Thickness: 1.0mm
- Surface finish: LeadFree HASL(the default also works, but it will be much more expensive.)
- The rest: you can leave it on the default settings.

Next, scroll down and enable "PCB Assembly". Choose "Assemble top side", and set the PCBA type to "Economic".

After that, simply match the parts to the correct ones, and click order. For me it was around $60.

### Step 2: Writing some firmware.

Due to this being a devboard, there is no premade firmware. Instead, here is a short guide on how to use all functions of the pcb in your own firmware:
- Buttons are on GPIO10-GPIO13. When pressed they are connected to GND, so enable pull-up.
- Display is driven over I2C:
    - GPIO4: SDA
    - GPIO5: SCL
    - GPIO7: RESET
    - GPIO14: power supply to display on/off
    - I2C address: 0x3C.
    - Information on how to drive it can be found [here](https://cursedhardware.github.io/epd-driver-ic/SSD1315.pdf).





---
AI Disclosure:
I have used AI during this project to help with research. Everything has been fact-checked from the appropriate datasheets.