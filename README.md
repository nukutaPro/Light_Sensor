# RyTech Light Sensor

A compact, coin-cell-powered Zigbee ambient light sensor designed by RyTech Innovation.

The project combines PCB engineering, low-power wireless sensing, and mechanical enclosure design.

## Hardware

| Component | Purpose |
| --- | --- |
| Silicon Labs MGM240S | Zigbee wireless communication |
| Texas Instruments OPT3004 | Ambient light measurement |
| CR2032 | Battery power |
| Red status LED | Visual indication |
| SWD programming pads | Programming and debugging |

## Design Features

- Four-layer PCB designed in KiCad
- Compact coin-cell-powered architecture
- Zigbee connectivity
- Ambient light sensing
- SWD programming interface
- Custom enclosure with optical isolation

## Optical Design

The enclosure lid includes a raised shroud around the light sensor.

Its purpose is to reduce interference from the onboard status LED while maintaining the sensor's view of ambient light.

## Project Status

**Revision:** v3.0C

The PCB and enclosure design are documented. Hardware verification remains in progress.

## Getting Started

1. Open the KiCad project.
2. Review the schematic, PCB layout, and BOM.
3. Assemble the PCB.
4. Connect a compatible SWD debugger.
5. Program the module with suitable firmware.
6. Verify power consumption and Zigbee communication.

## Verification Checklist

- [ ] Verify SWD programming
- [ ] Verify Zigbee pairing
- [ ] Confirm ambient light readings
- [ ] Measure active and sleep current
- [ ] Measure LED interference
- [ ] Verify enclosure optical isolation
- [ ] Test sensor response at different angles

## Engineering Focus

This project demonstrates system-level engineering across electronics, firmware interfaces, and mechanical design.

## Author

**RyTech Innovation**

[Website](https://www.rytech-innovation.com/)
