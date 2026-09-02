# PLT Box

Progressive Lowering of Temperature (PLT) is a method for low-temperature dehydration of biological cells and tissues using solvents such as ethanol or acetone. The sample is dehydrated as the temperature drops from 4 °C to −20 °C, infiltrated with a methacrylate resin (e.g. LR White) at −20 °C, and then UV-polymerised at −20 °C before returning to room temperature for sectioning and imaging.

The PLT Box is used as part of the [EasyIRF protocol](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT) to preserve fluorescence into resin for post-embedding correlative light and electron microscopy (CLEM). It replaces the automated freeze-substitution unit and liquid nitrogen normally required for In-Resin Fluorescence protocols, making the EasyIRF protocol cheaper and more accessible.

The PLT Box consists of an off-the-shelf compressor-based portable cooler with custom electronics. The electronics comprise two boards — a **controller board** and an **LED panel board** — connected by a ribbon cable, keeping heat-producing components outside the cooler.

Two cooler boxes have been tested: the **Alpicool C20** and the **Philips TB5301**. Both perform similarly; the Philips reaches −20 °C slightly faster.

![Freezers tested](images/fig1-freezers-tested.png "Freezers tested.")

**Figure 1.** Freezers tested.

---

## What to order

### Cooler box
Either an Alpicool C20 or a Philips TB5301 (or equivalent compressor-based cooler accepting 12–24 V DC).

### PCBs
Order the assembled PCBs using the [Manufacturing Files](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files) (BOM, Gerbers, Pick and Place). See the [PCB ordering guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Ordering-the-assembled-Printed-Cricuit-Boards) for step-by-step instructions.

### Power supply
The controller board is designed to work with a [Mean Well GST220A24-R7B](https://www.digikey.co.uk/en/products/detail/mean-well-usa-inc/GST220A24-R7B/7703643) 24 V PSU. This PSU can also power the cooler via dedicated screw terminals (most compressor coolers accept 12–24 V).

### 3D printed enclosure and acrylic sheet
Print the enclosure and cut the acrylic lid using the manufacturing files in the [Enclosure manufacturing](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Enclosure%20manufacturing) folder. You will need **10× M3×5mm heat-set threaded inserts**: 8 for the enclosure walls and lid, and 2 dedicated to the XT60 panel-mount connector. The acrylic lid is transparent so the OLED is visible without opening the box.

> **Adapting to a different freezer:** The enclosure design can be modified to re-route cable exits to whichever sides suit your freezer geometry. The acrylic lid can also be modified to rotate the OLED display orientation if needed. Both source files are in the repository.

### Panel-mount components (fitted to the enclosure)
| Component | Part | Link |
|-----------|------|------|
| XT60 panel-mount female connector (freezer power) | — | [Amazon](https://www.amazon.co.uk/dp/B0DBV3KZRX) |
| Panel-mount PSU connector | Kycon KPJX-PM-4S-S | [Digikey](https://www.digikey.co.uk/en/products/detail/kycon-inc/KPJX-PM-4S-S/9990082) |
| Panel-mount power switch | RS 180-375 | [RS Components](https://uk.rs-online.com/web/p/rocker-switches/0180375) |
| Spade connectors (for power switch wiring) | RS 208-2464 | [RS Components](https://uk.rs-online.com/web/p/spade-connectors/2082464) |

### LED panel mounting
[Adhesive PCB spacers](https://www.digikey.co.uk/en/products/detail/essentra-components/CBABS015A/8030527) — used to fix the LED panel to the inside of the freezer lid with no drilling required.

### Wiring components
- Ferrule crimping tool + assorted ferrules (strongly recommended for all screw terminal connections)
- Hook-up wire, minimum **16 AWG** for all connections between panel-mount components and the PCB. Example: [RS 208-1069](https://uk.rs-online.com/web/p/hook-up-wire/2081069)

### I2C peripherals
| Component | Link |
|-----------|------|
| Adafruit I2C QT Rotary Encoder with NeoPixel | [Adafruit 4991 / Digikey](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/4991/14302511) |
| 0.96" OLED display (SSD1306 I2C, 128×64) | [Adafruit 938 / Digikey](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/938/5774238) |
| Magnetic door switch | [Adafruit 375 / Digikey](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/375/6691113) |
| STEMMA QT cable 10 cm (PCB → OLED) | [Adafruit 4210 / Digikey](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/4210/10230021) |
| STEMMA QT cable 5 cm (OLED → encoder) | [Adafruit 4399 / Digikey](https://www.digikey.co.uk/en/products/detail/adafruit-industries-llc/4399/10824268) |

### Other
- Three K-type thermocouple probes with bare wire ends (connected directly to screw terminals on the PCB)
- MicroSD card (FAT32 formatted)
- Ribbon cable, 30 cm ([Amazon](https://www.amazon.co.uk/dp/B0GFVGLCDG), or [Digikey](https://www.digikey.co.uk/en/products/detail/molex/0150200665/22207279))

---

## Manufacturing

### PCBs
Order the assembled PCBs as described in the [What to order](#what-to-order) section above. The **controller board** and **LED panel board** are manufactured as two separate PCBs.

### 3D printed enclosure
Print the enclosure body from the [PLTBox_enclosure_(3D-print).stp](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Enclosure%20manufacturing/PLTBox_enclosure_(3D-print).stp) file on any FDM printer.

### Acrylic plate
Cut the acrylic plate on a laser cutter using the [PLTBox_enclosure_lid_(laser-cut).pdf](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Enclosure%20manufacturing/PLTBox_enclosure_lid_(laser-cut).pdf) file.

> **Optional finishing:** The reference build uses laser engraving to add two touches. The **top surface** has labels engraved next to each connector hole and wire entry point for easy identification. The **bottom surface** is fully engraved except for a clear window over the OLED — this gives the plate a frosted appearance, hides the internal components, and makes the OLED stand out cleanly. Both are cosmetic; a plain-cut plate works fine if you don't have access to a laser engraver.

---

## Assembly guide

### Step 1 — Assemble the 3D printed enclosure

1. Press **10× M3 heat-set threaded inserts** into the recesses using a soldering iron: 8 for the enclosure walls and acrylic plate mounting points, and 2 for the XT60 connector. (see [How to video](https://www.youtube.com/watch?v=P7nHyI1TwKY))

![Enclosure with threaded inserts](images/fig2-enclosure-threaded-inserts.png "Enclosure with threaded inserts.")

**Figure 2.** Enclosure with threaded inserts being pressed in.

2. Prepare the wires for each panel-mount component before fitting — access to solder joints is difficult once connectors are locked into the enclosure:

   - **XT60 panel-mount female connector** ([Amazon](https://www.amazon.co.uk/dp/B0DBV3KZRX)) — solder one red (+) wire (18 cm) and one black (−) wire (18 cm) to the connector pins. Slide heat shrink over each joint and shrink in place. Crimp a ferrule onto the free end of each wire.
   - **PSU connector** ([Kycon KPJX-PM-4S-S](https://www.digikey.co.uk/en/products/detail/kycon-inc/KPJX-PM-4S-S/9990082)) — solder a red wire (6 cm, pin 1) and a black wire (18 cm, pin 2) to the connector. Add heat shrink over each joint. Fit a spade connector onto the free end of the red wire; crimp a ferrule onto the free end of the black wire.
   - **Power switch** — prepare a red wire (18 cm) with a spade connector on one end and a ferrule on the other. The switch itself snaps into its cutout; the pre-prepared wire is attached after mounting.

   Then fit the components into their cutouts on the enclosure:
   - **XT60 connector** — secure into the 2 dedicated heat-set inserts with **countersunk M3×? mm screws** *(length TBC)*.
   - **PSU connector** — secure with **M2.5×? mm screws** *(length TBC)*.
   - **Power switch** — snaps into its cutout; attach pre-prepared wires using [spade connectors](https://uk.rs-online.com/web/p/spade-connectors/2082464) (RS 208-2464) after mounting.

![Enclosure with panel-mount components](images/fig3-enclosure-panel-mount-components.png "Enclosure with panel-mount components.")

**Figure 3.** Enclosure with panel-mount components fitted.

Crimp a ferrule onto every wire end before inserting it into a screw terminal. This prevents stray strands and makes connections more reliable.

3. **PSU (24 V input):** Run wires from the panel-mount PSU connector to the corresponding screw terminals on the controller board.

4. **Power switch:** Wire the panel-mount switch in series with the 24 V supply line to the board, using the screw terminals. The switch cuts all power to the controller PCB when off.

5. **Freezer power (XT60):** Cut the original car-power connector off the freezer's DC cable, leaving approximately **60 cm** of cable — enough to reach the enclosure with some slack. Solder the cable directly to an [XT60 male plug](https://www.amazon.co.uk/dp/B0DBV3KZRX). The panel-mount XT60 female on the enclosure then connects via wires to the cooler screw terminals on the board. This allows the controller to switch the freezer on/off via GPIO33.

   > ⚠️ **Check polarity before soldering.** Identify the positive (+) and negative (−) conductors on the freezer cable (usually marked or colour-coded) and verify which pin of the XT60 plug is which before applying solder. Reversing polarity will damage the controller board.

![Freezer custom cable](images/fig4-freezer-custom-cable.png "Freezer custom cable.")

**Figure 4.** Custom cable: XT60 male plug soldered to the freezer DC cable.

6. Place the controller PCB into the 3D printed enclosure and secure it with **4× M3×4 mm screws** into the threaded inserts.

7. Mount the **OLED** and **rotary encoder** boards onto the acrylic plate with M2.5 screws — orientation is screw → acrylic plate → board → nut:
   - OLED: **M2.5×8 mm** screws + nuts
   - Encoder: **M2.5×14 mm** screws + nuts

8. Connect the **I2C chain** using STEMMA QT cables:
   - **10 cm cable** from the STEMMA QT connector on the PCB to the OLED display.
   - **5 cm cable** from the OLED to the rotary encoder.

![Controller board connections](images/fig5-controller-board-connections.png "Controller board connections.")

**Figure 5.** Controller board with all connections made.

> **Adapting to a different freezer:** The enclosure cable exits can be repositioned in the 3D model to suit your freezer geometry. The acrylic lid can also be modified to rotate the OLED display orientation. Source files are in the repository.

### Step 2 — Mount the components on the freezer

1. Attach [adhesive PCB spacers](https://www.digikey.co.uk/en/products/detail/essentra-components/CBABS015A/8030527) to the back (non-LED side) of the LED panel. These lift the board off the surface and allow air circulation.

2. Clean and dry the inside surface of the freezer lid. Peel the spacer adhesive and press the LED panel firmly onto the lid, LEDs facing downward into the chamber. Hold in place for a minute to allow the adhesive to set.

![LED panel with adhesive spacers](images/fig6-led-panel-adhesive-spacers.png "LED panel with adhesive spacers.")

**Figure 6.** LED panel with adhesive spacers attached to the back, attached to the inner side of the freezer door.

3. Connect the [30 cm ribbon cable](https://www.amazon.co.uk/dp/B0GFVGLCDG) between the LED panel and the controller board.

4. Attach the **enclosure** (containing the controller PCB) to the top of the freezer lid using strips of [double-sided foam tape](https://www.accu.co.uk/double-sided-foam-tape/768139-HDSFT-10-12-PE-BL). Use enough strips to accommodate the surface texture of the lid.

> **Important — ribbon cable alignment:** Before fixing the enclosure permanently, position it so that the controller PCB (on top of the lid) sits directly above the LED panel PCB (on the underside of the lid). The 30 cm ribbon cable connecting them should have some slack but must not be under tension or sharply bent. Adjust the enclosure position before the foam tape sets.

5. Fit the **magnetic door switch**: fix the sensor half to the freezer body and the magnet to the lid, at a position where they align when the lid is closed. Route the sensor cable out of the freezer.

![Components attached to the freezer](images/fig7-components-attached-freezer.png "Components attached to the freezer.")

**Figure 7.** Enclosure taped to lid top; door switch fitted.

### Step 3 — External Wiring

1. **Magnetic door switch:** Route the switch cable to the enclosure and connect the two wires to the door-switch screw terminals on the board. Polarity does not matter for the normally-closed switch.

2. **Thermocouples:** Connect up to three K-type probes (bare wire ends) directly into the thermocouple screw terminals on the PCB (T1, T2, T3). Suggested placement: one near the sample, one near the LED panel, one for ambient reference.

3. **Cooler:** Connect the cooler cable to the XT60 port on the back of the enclosure.

4. **PSU:** Connect the PSU wire to the circular port on the back of the enclosure.

Once the door switch and thermocouples are routed, the acrylic enclosure can be fixed: secure the acrylic plate onto the enclosure with **4× M3×8 mm button-head screws**. The OLED should be visible through the clear plate.

![Enclosure closed all faces](images/fig8-enclosure-closed-faces.png "Enclosure closed — all faces.")

**Figure 8.** All faces of the closed enclosure showing the PSU connector, XT60 port, power switch, and OLED display.

![Control board wired](images/fig9-freezer-connection.png "Freezer cable connected to the enclosure.")

**Figure 9.** Freezer cable connected to the enclosure.

> **Secure all cables on the door.** The ribbon cable and thermocouple wires run across a moving surface and can be damaged by repeated opening and closing of the lid. Once wiring is complete, route them flat against the door and fix them in place with tape — electrical tape works well, but any tape that holds securely is fine. Make sure there is enough slack for the lid to open fully without pulling on any connection.

![Secure wiring](images/fig10-secure-wiring.png "Secure wiring.")

**Figure 10.** Secure wires and ribbon cable with tape at the edge of the cooler door.

### Step 4 — Flash the firmware

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) (2.x recommended) and add ESP32 board support:
   - Go to **File → Preferences** and add this URL to *Additional Boards Manager URLs*:
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
   - Open **Tools → Board → Boards Manager**, search for `esp32`, and install **esp32 by Espressif Systems** (version 3.x).

2. Install the required libraries via **Tools → Manage Libraries**:

   | Library | Purpose |
   |---------|---------|
   | Adafruit GFX Library | Graphics primitives |
   | Adafruit SSD1306 | OLED display driver |
   | Adafruit seesaw Library | I2C rotary encoder |
   | Adafruit MAX31855 library | Thermocouple interface |
   | SD (built-in) | SD card file system |
   | WiFi, WebServer, ESPmDNS (built-in) | Networking |

3. Download the firmware from the repository:
   [UV_Cryo_V6-04.ino](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Electronics/Firmware/UV_Cryo_V6-04.ino)

> ⚠️ **Close the freezer lid before flashing.** The door switch is wired to GPIO12, which is a strapping pin on the ESP32. If GPIO12 is HIGH (door open) at boot, the ESP32 selects the wrong flash voltage and will fail to start. Always ensure the lid is closed — and the magnetic switch engaged — before connecting USB or pressing Upload.

4. Connect the controller board to your computer via USB (the CP2104 USB-serial chip is on-board). Select:
   - **Board:** `ESP32 Dev Module` — from the **Espressif** package installed above. Do **not** use an Adafruit ESP32 board definition; those target different hardware and can cause upload or runtime issues.
   - **Flash Size:** `16MB` (matches the ESP32-WROOM-32D on the PCB)
   - **Partition Scheme:** `Default 4MB with spiffs` (or `Huge APP` if you get a "sketch too large" error)
   - **Upload Speed:** `921600`
   - **Port:** the COM/tty port that appears when you plug in the board

![Flashing parameters](images/fig11-flashing-parameters.png "Flashing parameters.")

**Figure 11.** Flashing parameters on Arduino software.


   > **Note on compile time:** The first compile is slow (2–5 min) because the WiFi/networking stack is large — this is normal. Subsequent compiles are much faster as Arduino caches unchanged files. Make sure the cache is enabled under **File → Preferences → "Compiler warnings"** (the cache folder should be set).

5. Click **Upload**. Once complete, open the Serial Monitor (115200 baud) to verify boot messages.

6. On first boot, the OLED will prompt you to set the startup time — see [Power-on](#power-on) below.

---

## Using the PLT Box

### Power-on

> ⚠️ **Always close the freezer lid before switching on.** The door switch is connected to GPIO12, an ESP32 strapping pin. If the lid is open (GPIO12 HIGH) when power is applied, the ESP32 will boot incorrectly. This applies every time the system is powered on.

1. Insert a FAT32-formatted MicroSD card into the slot on the controller board.
2. Connect the 24 V PSU.
3. Turn the power switch on. The cooler will start and the OLED will display the startup time setup screen.
4. Use the rotary encoder to set the current date and time — rotate to change each field, press to confirm. The clock has no battery backup, so this is required on every power-on for accurate log file timestamps. Time is also synced automatically once a device connects to the web interface.

### Adjusting UV intensity

Rotate the encoder knob to set UV output from 0–100% in 5% steps. The encoder's NeoPixel glows **blue** when UV is active and **red** when output is off (door open or set to 0%).

The lid interlock automatically cuts UV whenever the lid is opened, and restores the previous level when it is closed.

### Data logging

1. Press the encoder button to **start logging**. The OLED shows `LOG` in the SD field.
2. A CSV file is created on the SD card (named by timestamp if the clock is set, otherwise `LOG_XXXX.CSV`) and updated every 60 seconds.
3. Press the button again to **stop logging**. Wait for the OLED to update before removing the card.

Log columns: `timestamp, pwm, enabled, T1_C, T2_C, T3_C, Door`

### Web interface

Connect to the WiFi access point broadcast by the board:
- **SSID:** `PltBox`
- **Password:** `PltBox!`

Open a browser and navigate to **http://PLTBox.local** (or the IP shown in the Serial Monitor). The dashboard shows live temperatures, UV output level, and door state, and syncs the clock automatically.

---

## Resources

| Resource | Link |
|----------|------|
| Firmware source | [UV_Cryo_V6-04.ino](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Electronics/Firmware/UV_Cryo_V6-04.ino) |
| PCB manufacturing files | [BOM, Gerbers, Pick & Place](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files) |
| 3D print file | [PLTBox_enclosure_(3D-print).stp](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Enclosure%20manufacturing/PLTBox_enclosure_(3D-print).stp) |
| Laser cut file | [PLTBox_enclosure_lid_(laser-cut).pdf](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/blob/main/documentation/PLT_Box/Enclosure%20manufacturing/PLTBox_enclosure_lid_(laser-cut).pdf) |
| PCB ordering guide | [Wiki: Ordering assembled PCBs](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Ordering-the-assembled-Printed-Cricuit-Boards) |
| Technical reference | [Pin assignments, electrical specs, component list](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/PLT-Box-Technical-Reference) |

---

<div align="center">

**Francis Crick Institute** — *Research. Discovery. Innovation.*

</div>
