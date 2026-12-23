---
title: TTL / CMOS IC Tester
date: 2026-12-23
description: Assembly and use
---

## How it works

[https://www.youtube.com/embed/VIDEO_ID](https://www.youtube.com/embed/VIDEO_ID)

The IC Tester is an Arduino Mega shield that tests 74xx and 4000 series logic chips. It applies test patterns through a 24-pin ZIF socket and compares the outputs with a built-in list of 198 chips. Use Auto Detect to identify an unmarked chip, or pick a part number and test it.

## What's Included

![IC Tester kit contents](/assets/images/ictester/kit.jpg)

- IC Tester PCB
- 24-pin ZIF socket
- 128x64 I2C OLED display
- Rotary encoder
- 2 push buttons (Back and Reset)
- 3 LEDs: green, red, yellow
- 3 330 Ω resistors
- 1 0.1 µF capacitor (marked 104)
- Pin headers

## Assembly Instructions

You will also need an Arduino Mega, soldering supplies, wire cutters, and a PC with a USB port.

1. **Solder the resistors and capacitor.** Insert the three 330 Ω resistors (orange, orange, brown) at R1–R3 and the capacitor at C1. Neither part has a polarity. Flip the board, solder, and trim the leads.

2. **Insert the LEDs.** D7 is green, D8 is red, and D9 is yellow. LEDs must be inserted in the correct orientation — the longer leg should go in the hole on the opposite side of the flat mark on the board.

   ![LED long leg vs. short leg orientation](/assets/images/6116/longshort.jpg)![Flat mark orientation on the board](/assets/images/6116/flat.jpg)

3. **Insert the buttons, encoder, and ZIF socket.** SW1 is Back, SW2 is Reset, and SW3 is the rotary encoder. Match the notch on the ZIF socket to the notch marked on the board. Pin 1 is at the upper left.

4. **Check your work.** The board should look like this with the components inserted.

   ![Board with components inserted](/assets/images/ictester/inserted.jpg)

5. **Flip the board over and solder in the components.** Ensure that extra solder does not connect any pins, especially on the ZIF socket. Trim the extra wire length off the LED legs.

6. **Solder the OLED display.** The pins on the display (GND, VCC, SCL, SDA) must match the labels on the board.

7. **Prepare the riser pins.** Cut the pins to fit into the series of holes on the edges of the board. Extra pins can be saved or discarded.

8. **Insert the pin sets** as shown.

   ![Pin sets inserted into the board](/assets/images/ictester/pins.jpg)

9. **Solder the pins from the top of the board**, then install the completed shield on your Arduino Mega.

10. **Install the Arduino IDE.** Download and install the [Arduino IDE software](https://www.arduino.cc/en/software).

11. **Install the display library.** Select **Sketch > Include Library > Manage Libraries**, search for **Adafruit SSD1306**, and click **Install**. Click **Install all** when it asks about dependencies.

12. **Download the IC Tester source code.** Go to the [IC Tester repository](REPO_URL), select **Code > Download ZIP**, then extract the ZIP file and save `ic_tester_mega.ino`.

13. **Connect your Arduino Mega to your computer via USB.**

14. **Configure the Arduino IDE.** Launch the IDE and make sure **Arduino Mega** and your correct COM port are both selected under the **Tools** menu.

15. **Open the sketch.** Select **File > Open**, then select the `ic_tester_mega.ino` file you downloaded in step 12. Click **OK** if the IDE asks to move it into a folder.

16. **Upload the sketch.** Select **Sketch > Upload** to load the code onto your Arduino.

17. **Test the build.** The display should show IC TESTER and the chip count. Open **Wiring test** and run **LED test** and **Inputs monitor** to check the LEDs, knob, and buttons. Hold Back to leave the monitor.

### If something doesn't work

- **Display stays blank and the red LED blinks.** The Mega can't find the display. Check the solder joints and the pin order. Some displays use address 0x3D. Change `OLED_ADDR` near the top of the sketch and upload again.
- **The knob turns the wrong way.** Change `ENC_REVERSE` near the top of the sketch.
- **One click skips two entries.** Change `ENC_TRANSITIONS_PER_DETENT` from 4 to 2.

## Using the IC Tester

1. Power the Arduino from USB. The menu appears.

2. Insert one chip with the ZIF lever up. Put the chip at the top of the socket with pin 1 in the upper left, next to the notch. Smaller chips leave the lower rows empty. Lower the lever.

3. **Auto detect chip** identifies a chip. Choose the pin count (14, 16, 20, or 24), then follow the prompt to start the search. The matches are listed. Turn the knob to scroll.

4. **Pick chip manually** tests a chip you choose. Turn the knob to scroll the list, press to select, insert the chip, and press again to test. Spin the knob fast to skip ahead.

5. **Green LED = pass, red LED = fail, yellow LED = testing.** The screen shows PASS or FAIL. A fail shows which test vector failed. Press the knob to test again, or Back to return.

6. Press Back to return to the previous screen. Press Reset to restart the tester.

Insert and remove chips only while a menu is showing, never during a test. Test one chip at a time.

The tester checks logic function only. It can't tell a 74LS chip from a 74HC chip, and chips with the same function can match together. A 7420, 7440, and 7413 are all dual 4-input NAND gates, so read the markings on the chip. The chips are powered from the Mega's I/O pins, so use it for logic chips, not for parts that drive heavy loads.

The full chip list is in the sketch, near the top.

## Schematic

![IC Tester schematic](/assets/images/ictester/schematic.png)

## Parts List

- [Download BOM (XLSX)](/assets/images/ictester/BOM_ICTester.xlsx)
- [IC Tester source code](REPO_URL)

## Buy the Kit

- [BSG Electronics](https://bsgelectronics.com/PRODUCT_PAGE)
- [eBay](https://www.ebay.com/itm/ITEM_ID)

## BSG Electronics Blog

- BSG Electronics Blog

Technical articles and build notes
