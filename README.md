# RyTech Light Sensor

A compact, battery-powered Zigbee light sensor designed to detect when the **Comelit 6721W** indoor monitor lights up during a doorbell call. The goal is to trigger a silent smart-home notification while the monitor is muted.

The sensor is mounted over the screen. A window and light shield in the enclosure are designed to limit interference from room light and the onboard status LED.

![Enclosure and PCB exploded view](build/renders/exploded_iso.png)

## Hardware

| Component | Purpose |
| --- | --- |
| Silicon Labs MGM240S | Zigbee radio and microcontroller |
| TI OPT3004 | Ambient light measurement and interrupt output |
| CR2032 | Battery power |
| SW1 and red LED | Pairing and status indication |
| J1, Tag-Connect TC2030-NL | SWD programming and debugging pads |

Revision C uses a **25 × 34.2 mm, four-layer PCB**. All components are on the front side. The two inner layers are ground planes. The board runs directly from the coin cell.

![Rev C PCB render](docs/images/v3/v3_3d_iso_front.png)

## Design and verification

The design targets a notification within 1–2 seconds and at least one month of battery life. Screen detection, radio range, latency and battery life still need verification on the assembled device.

The recorded KiCad DRC report lists **0 errors, 0 unconnected items and 2 warnings**. Electrical simulations cover supply behavior during radio bursts, I²C timing and LED current. Their results depend on the modeled battery and component values.

See [board notes](docs/BOARD.md), [simulation results](docs/SIMULATION.md) and [firmware settings](docs/FIRMWARE.md) for details.

## Repository guide

| Path | Contents |
| --- | --- |
| [ecad/](ecad/) | KiCad project, schematic, PCB, custom libraries and Gerbers |
| [mcad/](mcad/) | Enclosure configuration |
| [build/](build/) | Board and enclosure STEP models, STL files and renders |
| [docs/](docs/) | Requirements, BOM, design notes, programming and manufacturing guidance |
| [docs/reports/](docs/reports/) | Recorded ERC and DRC reports |

## Getting started

1. Open [Light_Sensor_v3.kicad_pro](ecad/Light_Sensor_v3.kicad_pro) in KiCad.
2. Review the [BOM](docs/BOM.md) and [ordering notes](docs/ORDER.md) before manufacturing.
3. Assemble the front side and check for shorts using the [build checklist](docs/checklist.txt).
4. Build a Zigbee application using the [firmware requirements](docs/FIRMWARE.md). This repository contains the hardware design only. You'll need to implement screen detection, pairing and reporting.
5. [Flash the board over SWD](docs/PROGRAMMING.md) and pair it before mounting. The button and programming pads face the screen.
6. Test the sensor in its enclosure by day and at night. Check that the [detection and battery targets](docs/REQUIREMENTS.md) hold at the intended mounting position.

**Battery safety** — Remove the CR2032 before applying external power to VBAT. Do not charge the coin cell.

## Project

Designed by [RyTech Innovation](https://www.rytech-innovation.com/).
