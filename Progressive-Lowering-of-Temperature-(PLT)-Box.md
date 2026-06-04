Progressive Lowering of Temperature (PLT) is a method for low temperature dehydration of biological cells and tissues using solvents such as ethanol or acetone. Dehydration of the sample as the temperature drops from 4°C to -20°C is followed by infiltration with a methacrylate resin such as LR White at -20°C, and then by UV polymerisation of the resin at -20°C, before returning the sample to room temperature for sectioning and imaging. PLT is used as part of the EasyIRF protocol to preserve fluorescence into resin for post-embedding correlative light and electron microscopy. The PLT Box replaces the automated freeze substitution unit and liquid nitrogen normally used for In Resin Fluorescence protocols, making the EasyIRF protocol cheaper and more accessible for light microscopy facilities and low resource situations. 

The PLT Box consists of an off-the-shelf compressor-based portable cooler box, modified with custom electronics. The electronics are designed to be manufactured as a single board, which can then be snapped into two boards: the controller Printed Circuit Board (PCB) and the LED panel PCB. The two panels can then be connected together with an A to A, 60 pin, FPC cable thus keeping most of the heat producing electronics on the outside of cooler box.  


<img width="302" height="198" alt="alpicool" src="https://github.com/user-attachments/assets/6e3f12ad-046c-4f68-bed9-fefb0f60b56e" />
<img width="244" height="198" alt="philips" src="https://github.com/user-attachments/assets/84e4977b-7ff2-4d1e-a739-caadaf1861b1" /> 


Two cooler boxes have been tested: An Alpicool C9 and a Philips TB5301. They both performed similarly with the Philips reaching -20 °C faster. The cooler boxes need to be slightly modified to allow for the mounting of the LED panel.  

The PCB design files can be found in [documentation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics).

A first version of the board was designed for testing the premises (light intensity, temperatures, curing times) while a second version was designed to address findings from the first, specifically:
* On board modulation of the LED intensity
* Smaller (in dimensions) LED panel with a denser LED pattern
* On board 3-point temperature monitoring
* Safety features: Thermal fuses, UV interlock and smart control
<img width="597" height="374" alt="v1" src="https://github.com/user-attachments/assets/c134c37c-9260-4754-9f62-9d3e742b1845" />
<img width="229" height="438" alt="v2" src="https://github.com/user-attachments/assets/b7ec7990-14fa-4593-9904-1b599c72e5a7" />


# PLT Box Control System

**Precision UV illumination for progressive lowering of temperature sample preparation**

---

## Overview

The PLT Box Control System is a purpose-built electronics platform designed for controlled UV illumination in PLT workflows. Built around the ESP32 microcontroller, this system integrates precision LED control, multi-point temperature monitoring, safety interlocks, and comprehensive data logging into a compact, research-ready package. Developed by the VP-CLEM-KIT team, this system enables reproducible sample preparation protocols to be run with full environmental monitoring and traceability.

---

## Repository Resources

| Resource | Description |
|----------|-------------|
| [Firmware Source](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Firmware/UV_Cryo_V5_20.ino) | ESP32 Arduino firmware (V5.20) |
| [Manufacturing Files](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files) | BOM, Gerbers, Pick and Place |
| [EDA Project](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/EDA) | EasyEDA schematic and PCB design |

---

## Ordering the Assembled PCBs

To order the assembled circuit boards download the Manufacturing Files from the link above and follow this [guide](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/Ordering-the-assembled-Printed-Cricuit-Boards).

---
## Other Components to Order

### Power supply
The contoller board is meant to be used with a [Mean Well GST220A24-R7B
](https://www.digikey.co.uk/en/products/detail/mean-well-usa-inc/GST220A24-R7B/7703643) power supply. The power supply can also power the freezer (most compressor automotive freezers accept 12 to 24V) via dedicated screw terminals.

### Stand-offs for LED panel mounting
It is highly recommended to mount the LED panel to the lid of the freezer using [stand-offs](https://www.digikey.co.uk/en/products/detail/dfrobot/FIT0225/25558529) in order to provide enough convection cooling though the back of the panel board. 

---
## Key Features

### Precision UV LED Control

| Specification | Value |
|---------------|-------|
| Control Resolution | 0-100% in 5% increments |
| PWM Frequency | 120 Hz |
| PWM Resolution | 10-bit (1024 levels) |
| Interface | Rotary encoder with push-button |
| Response | Real-time adjustment, <10ms latency |

The system drives a 120-element UV LED array through dedicated constant-current drivers (AL5809), ensuring uniform illumination intensity across the treatment area. PWM modulation enables fine-grained intensity control while maintaining spectral consistency.

---

### Automatic Safety Interlock

| Parameter | Value |
|-----------|-------|
| Sensor | VL53L0X Time-of-Flight |
| Range | 0-1000 mm |
| Threshold | 1000 mm (configurable) |
| Response | Immediate LED shutoff |
| Recovery | Automatic when door closes |

A proximity-based door interlock automatically disables UV output when the chamber door is opened. The VL53L0X ToF sensor provides reliable detection independent of ambient lighting conditions. When the door closes, UV output resumes at the previously configured intensity level.

---

### Multi-Channel Temperature Monitoring

| Channel | Interface | Temperature Range |
|---------|-----------|-------------------|
| T1 | MAX31855 (K-type thermocouple) | -200 to +1350 C |
| T2 | MAX31855 (K-type thermocouple) | -200 to +1350 C |
| T3 | MAX31855 (K-type thermocouple) | -200 to +1350 C |

Three independent thermocouple channels enable simultaneous monitoring of sample, chamber, and environmental temperatures. Hardware SPI communication ensures reliable readings even in electrically noisy environments. Built-in filtering rejects transient errors and sensor faults.

---

### Integrated Data Logging

| Feature | Specification |
|---------|---------------|
| Storage | MicroSD card (FAT32) |
| Format | CSV with ISO timestamps |
| Interval | 1 minute |
| Recorded Parameters | Time, PWM%, Temperatures (x3), Distance, Door state |
| Hot-swap | Supported with safe eject |

All operational parameters are logged to removable SD storage for post-experiment analysis and protocol documentation. The system supports hot-insertion of SD cards and performs continuous health monitoring during active logging sessions to prevent data corruption.

**Sample Log Entry:**
```
timestamp,pwm,enabled,T1_C,T2_C,T3_C,Dist_mm,Door
2025-01-13 14:32:00,75,1,-196.2,-194.8,22.5,45,CLOSED
```

---

### Web-Based Monitoring Interface

| Parameter | Value |
|-----------|-------|
| Connectivity | WiFi Access Point |
| Network SSID | `PLT_Box` |
| Hostname | `pltbox.local` (mDNS) |
| Protocol | HTTP |
| Update Rate | 1 Hz |

Connect any WiFi-enabled device to access real-time monitoring via the built-in web interface. Live trend plots display PWM output, distance readings, and all three temperature channels. Time synchronization from the connected device ensures accurate log timestamps.

**Web Interface Features:**
- Real-time value display with status indicators
- Rolling trend charts (60-point history)
- One-click time synchronization
- Door open/close status indication
- Mobile-responsive layout

---

### Local Display

| Display | 0.96" OLED (128x64 pixels) |
|---------|----------------------------|
| Interface | I2C @ 100 kHz |
| Update Rate | 1 Hz minimum |
| Shown Parameters | PWM%, T1/T2/T3, Distance, Door state, Time |

The integrated OLED display provides at-a-glance system status without requiring network connectivity. A distinctive "R" badge indicates active recording to SD card.

---

## Hardware Architecture

### Core Components

For full component details, see the [Bill of Materials (BOM)](../../blob/main/documentation/UV%20CryoCooler/Electronics/Manufacturing%20Files/BOM.csv).

| Component | Part Number | Function |
|-----------|-------------|----------|
| Microcontroller | ESP32-WROOM-32D (16MB) | System control, WiFi AP |
| Thermocouple Interface | MAX31855KASA+T (x3) | K-type cold-junction compensated |
| Distance Sensor | VL53L0CXV0DH/1 | Time-of-flight ranging |
| OLED Display | 0.96" I2C | Local status display |
| Gate Driver | MCP1416T-E/OT (x2) | MOSFET drive |
| Power MOSFET | IRFH8318TRPBF (x2) | LED array switching |
| LED Driver | AL5809-150P1-7 (x20) | Constant current (150mA) |
| USB-Serial | CP2104-F03-GM | Programming and debug |
| Voltage Regulator | K7805M-1000R3 | 5V/1A DC-DC |
| LDO Regulator | AP7365-33WG-7 | 3.3V for ESP32 |

### LED Array

| Parameter | Value |
|-----------|-------|
| LED Type | NTD3528U1 UV LED |
| Quantity | 120 elements |
| Driver | AL5809 constant-current |
| Configuration | 20 channels, 6 LEDs per channel |

---

## Electrical Specifications

### Power

| Parameter | Value |
|-----------|-------|
| Input Voltage | 12V DC nominal |
| Input Connector | 2.1mm barrel jack (KPJX-4S-S) |
| System Consumption | <500mA (LEDs off) |
| Peak Consumption | ~3.5A (full UV output) |

### Communication Interfaces

| Bus | Pins | Devices |
|-----|------|---------|
| I2C | SDA=GPIO23, SCL=GPIO22 | OLED (0x3C), VL53L0X (0x29) |
| SPI | SCK=GPIO5, MISO=GPIO19, MOSI=GPIO18 | MAX31855 x3, SD Card |
| PWM | GPIO32 | LED driver modulation |

### Chip Select Assignments

| Device | CS Pin |
|--------|--------|
| Thermocouple 1 | GPIO16 |
| Thermocouple 2 | GPIO17 |
| Thermocouple 3 | GPIO2 |
| SD Card | GPIO4 |

### Encoder Interface

| Signal | GPIO | Notes |
|--------|------|-------|
| Channel A | GPIO35 | Interrupt-driven, external pull-up |
| Channel B | GPIO34 | Interrupt-driven, external pull-up |
| Button | GPIO14 | Internal pull-up, toggles logging |

---

## Firmware

The complete firmware source is available at: [UV_Cryo_V5_20.ino](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Firmware/UV_Cryo_V5_20.ino)

| Property | Value |
|----------|-------|
| Platform | ESP32 Arduino Core v3.x |
| IDE Compatibility | Arduino IDE, PlatformIO |
| Current Version | V5.20 |

### Required Libraries

| Library | Purpose |
|---------|---------|
| Adafruit_GFX | Graphics primitives |
| Adafruit_SSD1306 | OLED display driver |
| Adafruit_VL53L0X | ToF distance sensor |
| Adafruit_MAX31855 | Thermocouple interface |
| SD | SD card file system |
| WiFi | ESP32 WiFi stack |
| WebServer | HTTP server |
| ESPmDNS | mDNS hostname resolution |

---

## Mechanical

| Parameter | Value |
|-----------|-------|
| PCB Layers | 2 |
| Mounting | 6x M3 mounting holes |
| Thermocouple Connectors | DB125-2.54-2P (x3) |
| LED Connections | FPC 6-pin (x2) |
| Cooler Connection | XY103-5.0-2P screw terminal |

For PCB fabrication, see [Gerber Files](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files).

---

## Operating Modes

### Normal Operation

1. Power on via 12V DC input
2. Connect to `PLT_Box` WiFi network (password: see device label)
3. Navigate to `http://pltbox.local` or device IP
4. Adjust UV intensity via rotary encoder
5. Monitor temperatures and logging status on OLED or web interface

### Data Logging

1. Insert FAT32-formatted MicroSD card
2. Press encoder button to start logging
3. "R" badge appears on OLED display
4. Data logged every 60 seconds
5. Press encoder button again to stop
6. Wait for file close before removing card

### Safety Interlock Behavior

| Door State | Distance | UV Output |
|------------|----------|-----------|
| Closed | <1000 mm | Active (user-set level) |
| Open | >=1000 mm | Forced OFF (0%) |
| Closing | Transition | Restores previous level |

---

## Applications

- Controlled temperature drop from 4°C to -20°C for PLT protocols
- Hold at -20°C during resin infiltration
- UV polymerisation of resins at -20°C
- Full data logging

---

## Document Information

| | |
|---|---|
| System | PLT Box Control System |
| Hardware Version | V2 |
| Firmware Version | V5.20 |
| Document Date | January 2025 |
| Team | VP-CLEM-Kit |

---

<div align="center">

**Francis Crick Institute**

*Research. Discovery. Innovation.*

</div>


