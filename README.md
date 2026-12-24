# 8051 – development boards

<img src="v2/board.webp" alt="Four-layer AT89S52 trainer with jumper matrix" width="100%" />

Three boards designed for Yale’s Digital Systems class, progressing from an AT89S51 programming breakout to a socketed AT89S52 development board with sensors, actuator interfaces, and a solderless jumper matrix.

## What's Inside

| Board | Purpose and status |
| --- | --- |
| [Breakout](breakout/) | AT89S51 programming board with an 11.0592 MHz oscillator |
| [V1](v1/) | AT89S51 trainer with display and switch inputs. The prototype only worked in part. |
| [V2](v2/) | AT89S52 trainer with a jumper matrix, USB-C, sensors and actuator interfaces. Untested. |

## V2 Modules & Features

| Module | Key Hardware & Features |
| --- | --- |
| **MCU Core** | Socketed **AT89S52** (DIP-40, 8 KB ISP Flash, 11.0592 MHz crystal) with full port headers |
| **USB Programmer & Console** | Onboard **ATmega32U4** (16 MHz) over USB-C for ISP programming + USB CDC serial console |
| **Power Inlets** | USB-C PD sink (**CYPD3177**) and 2.1×5.5 mm barrel jack (9–15 V) with reverse-polarity protection (**DMP3098L**) and PPTC fuses |
| **Power Rails** | 5 V / 3.5 A buck converter (**TPS54340**) + 3.3 V / 600 mA LDO (**AP2112K-3.3**) |
| **Signal Patch Matrix** | Breakaway pin-header jumper matrix + port bus selectors for solderless peripheral routing |
| **Displays** | 16×2 character LCD (**NHD-0216K1Z**, HD44780) + 4-digit 0.56″ common-anode 7-segment display (**CA56-12GWA**) |
| **4×4 Keypad** | 16 tactile switches arranged as a 4×4 matrix |
| **User I/O** | 16 LEDs (14 red, 2 green), 8-position DIP switch, extra tactile buttons, piezo buzzer (**PS1240P02BT**) |
| **Analog / ADC** | 12-bit, 8-channel SPI ADC (**MCP3208**) |
| **Analog Out & Sensors** | Dual 12-bit SPI DAC (**MCP4922**) buffered by **MCP6002**, 10 kΩ NTC thermistor, phototransistor (**PT334-6C**), dual 10 kΩ trimmers |
| **I²C Sensors** | Temperature sensor (**LM75BD**), RTC with **CR2032** backup (**DS3231MZ+**), 6-axis IMU (**LSM6DSO**, with BSS138 level shift; pin-compatible with LSM6DSL) |
| **Actuators** | Dual H-bridge motor driver (**DRV8833**, 1.5 A/ch), two SPDT power relays (**Omron G5LE-14**, 10 A), two 8-ch DMOS sink drivers (**TBD62083**), 4 servo headers |
| **External I/O** | 38 kHz IR receiver (**TSOP38238**), quadrature encoder and rangefinder headers, screw terminals |

## JLCPCB Order Files

- [Gerber archive](v2/jlcpcb/8051_DevBoard_V2-gerbers.zip)
- [BOM (SMD only, Economic)](v2/jlcpcb/8051_DevBoard_V2-bom-jlcpcb.csv) · [CPL (SMD only)](v2/jlcpcb/8051_DevBoard_V2-cpl-jlcpcb.csv)
- [Full BOM (SMD + THT)](v2/jlcpcb/full/8051_DevBoard_V2-bom-jlcpcb-full.csv) · [Full CPL](v2/jlcpcb/full/8051_DevBoard_V2-cpl-jlcpcb-full.csv)

## Earlier Hardware

### Programming breakout

[KiCad project](breakout/8051_breakout.kicad_pro) · [Schematic](breakout/8051_breakout.kicad_sch) · [Board](breakout/8051_breakout.kicad_pcb)

<p align="left">
  <img src="images/breakout.webp" alt="8051 programming breakout board" width="45.7%" />
  <img src="breakout/render-layout.webp" alt="8051 programming breakout PCB render" width="50.3%" />
</p>

### First trainer

[KiCad project](v1/8051.kicad_pro) · [Schematic](v1/8051.kicad_sch) · [Board](v1/8051.kicad_pcb)

<p align="left">
  <img src="images/v1.webp" alt="V1 trainer prototype" width="47.5%" />
  <img src="v1/render-layout.webp" alt="V1 trainer PCB render" width="48.5%" />
</p>

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

---

*November 2026*
