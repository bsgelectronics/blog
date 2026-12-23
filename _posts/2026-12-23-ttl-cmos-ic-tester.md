---
title: TTL / CMOS IC Tester
date: 2026-12-23
description: Assembly and use
published: true
---

## Overview and Usage Instructions

<iframe width="560" height="315" src="https://www.youtube.com/embed/4PrlfrTfCek" title="Binary Clock Kit overview and setup" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## How it works

This IC Tester kit is an Arduino Mega shield which tests 74xx and 4000 series logic chips. It applies test patterns through a 24-pin ZIF socket and compares the outputs with a built-in list of 198 chips. Use Auto Detect to identify an unmarked chip, or pick a part number and test it.
![Board with components inserted](/assets/images/tester/main.jpg)

## What's Included

![IC Tester kit contents](/assets/images/tester/parts.jpg)

- IC Tester PCB
- 24-pin ZIF socket
- 128x64 I2C OLED display
- Rotary encoder
- 2 push buttons (Back and Reset)
- 3 LEDs: green, red, yellow
- 3 330 Ω resistors
- 1 0.1 µF capacitor (marked 104)
- 3 Pin header strips

## Assembly Instructions

You will also need an Arduino Mega, soldering supplies, wire cutters, and a PC with a USB port.

1. **Solder the resistors and capacitor.** Insert the three 330 Ω resistors (orange, orange, brown) at R1–R3 and the capacitor at C1. Neither part has a polarity. Flip the board, solder, and trim the leads.

2. **Insert the LEDs.** D7 is green, D8 is red, and D9 is yellow. LEDs must be inserted in the correct orientation — the longer leg should go in the hole on the opposite side of the flat mark on the board.

   ![LED long leg vs. short leg orientation](/assets/images/tester/legs.jpg)

4. **Insert the buttons, encoder, and ZIF socket.** SW1 is Back, SW2 is Reset, and SW3 is the rotary encoder. Match the notch on the ZIF socket to the notch marked on the board. Pin 1 is at the upper left.

5. **Flip the board over and solder in the components.** Ensure that extra solder does not connect any pins. Trim the extra wire length off the LED legs.

6. **Solder the OLED display.** The pins on the display (GND, VCC, SCL, SDA) must match the labels on the board.

7. **Prepare the riser pins.** Cut the pins to fit into the series of holes on the edges of the board. Extra pins can be saved or discarded.

8. **Insert the pin sets** as shown.

   ![Pin sets inserted into the board](/assets/images/tester/underside.jpg)

9. **Solder the pins from the top of the board**, then install the completed shield on your Arduino Mega.

10. **Install the Arduino IDE.** Download and install the [Arduino IDE software](https://www.arduino.cc/en/software).

11. **Install the display library.** Select **Sketch > Include Library > Manage Libraries**, search for **Adafruit SSD1306**, and click **Install**. Click **Install all** when it asks about dependencies.

12. **Download the IC Tester source code.** Go to the [IC Tester repository](https://github.com/bsgelectronics/ttl-cmos-ic-tester), select **Code > Download ZIP**, then extract the ZIP file and save `ic_tester_mega.ino`.

13. **Connect your Arduino Mega to your computer via USB.**

14. **Configure the Arduino IDE.** Launch the IDE and make sure **Arduino Mega** and your correct COM port are both selected under the **Tools** menu.

15. **Open the sketch.** Select **File > Open**, then select the `ic_tester_mega.ino` file you downloaded in step 12. Click **OK** if the IDE asks to move it into a folder.

16. **Upload the sketch.** Select **Sketch > Upload** to load the code onto your Arduino.

17. **Test the build.** The display should show IC TESTER and the chip count. Open **Wiring test** and run **LED test** and **Inputs monitor** to check the LEDs, knob, and buttons. Hold Back to leave the monitor.

## Using the IC Tester

1. Power the Arduino from USB. The menu appears.

2. Insert one chip with the ZIF lever up. Put the chip at the top of the socket with pin 1 in the upper left, next to the notch. Smaller chips leave the lower rows empty. Lower the lever.

3. **Auto detect chip** identifies a chip. Choose the pin count (14, 16, 20, or 24), then follow the prompt to start the search. Note that multiple possible matches may be discovered.

4. **Pick chip manually** tests a chip you choose. Turn the knob to scroll the list, press to select, insert the chip, and press again to test.

5. **Green LED = pass, red LED = fail, yellow LED = testing.** The screen shows PASS or FAIL. A fail shows which test vector failed. Press the knob to test again, or Back to return.

Insert and remove chips only while a menu is showing, never during a test.

The tester checks logic function only. It can't tell a 74LS chip from a 74HC chip.  Chips with the similar functions will come up as possible duplicate matches. 

## Schematic

![IC Tester schematic](/assets/images/tester/schematic.png)

## Parts List

- [Download BOM (XLSX)](/assets/images/ictester/BOM_ICTester.xlsx)
- [IC Tester source code](https://github.com/bsgelectronics/ttl-cmos-ic-tester)

## Buy the Kit

- [Buy at BSG Electronics](https://bsgelectronics.com/ttl-cmos-component-tester-kit-for-arduino-mega-2560/)
- [Buy at eBay](https://www.ebay.com/itm/168944869087)
