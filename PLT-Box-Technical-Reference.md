# PLT Box — Technical Reference

This page covers hardware specifications, pin assignments, and firmware details for the PLT Box controller (V2 PCB, firmware V6.x). For assembly and operating instructions see the [main PLT Box page](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/wiki/PLT-Box).

---

## Hardware overview

| Component | Part | Function |
|-----------|------|----------|
| Microcontroller | ESP32-WROOM-32D (16 MB) | System control, WiFi AP |
| Thermocouple interface | MAX31855KASA+T × 3 | K-type cold-junction compensated |
| OLED display | SSD1306 0.96" I2C (0x3D) | Local status display |
| Rotary encoder | Adafruit I2C QT seesaw (0x36) | Intensity control + logging toggle |
| Gate driver | MCP1416T-E/OT × 2 | MOSFET drive |
| Power MOSFET | IRFH8318TRPBF × 2 | LED array switching |
| LED driver | AL5809-150P1-7 × 20 | Constant current (150 mA per channel) |
| USB-serial | CP2104-F03-GM | Programming and debug |
| DC-DC regulator | K7805M-1000R3 | 5 V / 1 A |
| LDO regulator | AP7365-33WG-7 | 3.3 V for ESP32 |

Full BOM: [Manufacturing Files / BOM.csv](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files)

---

## LED array

| Parameter | Value |
|-----------|-------|
| LED type | NTD3528U1 UV LED |
| Quantity | 120 elements |
| Configuration | 20 channels, 6 LEDs per channel |
| Driver | AL5809 constant-current (150 mA/channel) |
| PWM frequency | 120 Hz |
| PWM resolution | 10-bit (1024 levels), mapped to 0–100% in 5% steps |

---

## Power

| Parameter | Value |
|-----------|-------|
| Recommended PSU | Mean Well GST220A24-R7B (24 V) |
| Input connector | 2.1 mm barrel jack (KPJX-4S-S), centre-positive |
| System consumption (LEDs off) | < 500 mA |
| Peak consumption (100% UV) | ~3.5 A |

---

## Pin assignments

### I2C bus (SDA = GPIO23, SCL = GPIO22, 100 kHz)

| Device | Address |
|--------|---------|
| SSD1306 OLED | 0x3D |
| Adafruit seesaw encoder | 0x36 |

### SPI bus (SCK = GPIO5, MISO = GPIO19, MOSI = GPIO18)

| Device | CS pin |
|--------|--------|
| Thermocouple 1 (MAX31855) | GPIO16 |
| Thermocouple 2 (MAX31855) | GPIO17 |
| Thermocouple 3 (MAX31855) | GPIO2 |
| SD card | GPIO4 |

### Other pins

| Signal | GPIO | Notes |
|--------|------|-------|
| UV LED PWM | GPIO32 | LEDC 120 Hz, 10-bit |
| Cooler MOSFET | GPIO33 | HIGH = cooler ON (via MCP1416 gate driver) |
| Door switch | GPIO12 | INPUT_PULLUP; HIGH = door open (switch open) |

### Seesaw encoder (I2C internal pins)

| Signal | Seesaw GPIO |
|--------|-------------|
| Push-button | 24 |
| NeoPixel | 6 |

---

## Thermocouple connectors

Three screw-terminal connectors for K-type thermocouples (bare wire ends). Measurement range: −200 to +1350 °C. Cold-junction compensation is handled on-chip by the MAX31855.

---

## Mechanical

| Parameter | Value |
|-----------|-------|
| PCB layers | 2 |
| Mounting holes | 6 × M3 |
| Thermocouple connectors | DB125-2.54-2P × 3 |
| LED panel interconnect | 60-pin A-to-A FPC cable |
| Cooler power terminal | XY103-5.0-2P screw terminal |

PCB fabrication files: [Gerbers](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Manufacturing%20Files)

---

## Firmware

| Property | Value |
|----------|-------|
| Source | [UV_Cryo_V6.ino](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation/PLT_Box/Electronics/Firmware) |
| Platform | ESP32 Arduino Core v3.x |
| IDE | Arduino IDE 2.x or PlatformIO |

### Required libraries

| Library | Purpose |
|---------|---------|
| Adafruit GFX Library | Graphics primitives |
| Adafruit SSD1306 | OLED driver |
| Adafruit seesaw Library | I2C rotary encoder + NeoPixel |
| Adafruit MAX31855 library | Thermocouple interface |
| SD (built-in) | SD card file system |
| WiFi, WebServer, ESPmDNS (built-in) | Networking |

### WiFi / web interface

| Parameter | Value |
|-----------|-------|
| Mode | Access Point |
| SSID | `PltBox` |
| Password | `PltBox!` |
| Hostname | `cryoUV.local` (mDNS) |
| Update rate | 1 Hz |

### Data log format

CSV, written to SD card every 60 seconds while logging is active.

```
timestamp,pwm,enabled,T1_C,T2_C,T3_C,Door
2026-01-13 14:32:00,75,1,-19.8,-20.1,22.5,CLOSED
```

### Door interlock behaviour

| Door state | GPIO12 | UV output |
|------------|--------|-----------|
| Closed | LOW | Active (user-set level) |
| Open | HIGH | Forced OFF (0%) |
| Closing | Transition | Restores previous level |

---

## Version history

| PCB | Firmware | Key changes |
|-----|----------|-------------|
| V1 | — | Prototype: validated light intensity, temperatures, curing times |
| V2 | V5.x | On-board LED intensity modulation, denser LED panel, 3-point temperature monitoring, safety features (thermal fuses, UV interlock) |
| V2 | V6.x | Replaced VL53L0X ToF door sensor with magnetic switch; replaced GPIO rotary encoder with Adafruit I2C seesaw encoder |

---

<div align="center">

**Francis Crick Institute** — *Research. Discovery. Innovation.*

</div>
