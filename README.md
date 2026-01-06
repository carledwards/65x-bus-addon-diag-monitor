# 65x Bus DiagModule

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

A diagnostic display daughter card for 65x Bus I/O cards.

## Overview

The DiagModule is a small piggyback PCB that mounts above the address decode logic on I/O cards, displaying the configured slot address. It plugs into a standard 1×8 pin header present on compatible cards (VIA I/O, I²C Utility, Prototype cards).

### Features

- Displays configured I/O slot address (e.g., "$8200")
- Visual activity indicator when card is accessed
- Small form factor (piggyback mount)
- USB-C for firmware updates (optional)
- Multiple display options

## Variants

| Variant | Display | MCU | Notes |
|---------|---------|-----|-------|
| LED | 4-digit 14-segment (HT16K33) | ATtiny1614 | Retro aesthetic |
| OLED | 0.96" 128×64 SSD1306 | RP2040 | More detail |

## Connector Pinout

Standard 1×8 header (directly connect to host card):

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | GND | Ground |
| 2 | VCC | Power (+5V or +3.3V) |
| 3 | SLOT0 | Slot address bit 0 |
| 4 | SLOT1 | Slot address bit 1 |
| 5 | SLOT2 | Slot address bit 2 |
| 6 | SLOT3 | Slot address bit 3 |
| 7 | SEL_n | Card select (directly low when addressed) |
| 8 | GND | Ground |

## Operation

The DiagModule MCU reads SLOT0–3 at startup, calculates the address range from the I/O map, and displays it. SEL_n drives an optional activity indicator.

## Hardware

KiCad project files are located in the `/hardware/` directory.

## Firmware

Firmware source code is located in the `/firmware/` directory (when available).

### Status

🚧 **In Development**

## Related

- [65x Bus Specification](https://github.com/carledwards/65x-bus-spec) — Full bus specification and documentation

## License

This work is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to use, modify, and manufacture this design for personal, non-commercial purposes with attribution. Commercial use requires permission from the author.

