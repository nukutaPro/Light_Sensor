# Light Sensor revision history

## Rev C · 10 December 2026

- Moved all components to the screen side to allow single-sided assembly. The board measures 25 × 34.2 mm. SW1 and J1 are accessible before mounting.
- Increased via diameter from 0.40 to 0.45 mm while keeping the 0.20 mm drill. Routing run 8 completed all nets. The board has 71 vias, including 20 ground stitching vias.
- Moved C3 to within 1.5 mm of the module supply pins and moved the antenna marking to the back silkscreen.
- Documented [hand assembly and factory assembly](ORDER.md) and an experimental [Pico SWD setup](PROGRAMMING.md).

The recorded [final DRC](reports/drc/v3_final.json) has two footprint warnings, zero errors and zero open connections. See [board checks](BOARD.md#10-checks-and-results) for schematic parity differences.

## Rev B · 9 December 2026

- Moved the pull-ups above U2. Routing the sensor nets and VBAT first connected the remaining open net in run 7.
- Replaced the green LED with a red KT-0603R and changed R5 to 470 Ω to improve LED current at low battery voltage.
- Marked the integrated antenna location and documented the [firmware settings](FIRMWARE.md) derived from simulation.

## Rev A · 9 December 2026

- Replaced the ESP32-C3, USB supply and charger with a coin-cell-powered MGM240S and an OPT3004 interrupt output.
- Added SWD pads, defined antenna keep-outs and configured the RF net class to accept the schematic's leading slash.
- Marked the internally connected contacts on BT1 and SW1. Added outer ground pours after routing and checked ground stitching separately.
- Run 4 left SCL open. Prioritizing the sensor nets in run 6 connected SCL but cut off the pull-up supply. See the [routing trials](BOARD.md#82-the-eight-runs).

## Earlier hardware

The [v2.2 baseline](BASELINE-v2.2.md), [placement study](PLACEMENT.md) and [electrical review](v2.2_REVIEW.md) describe the ESP32 board. Its USB and battery procedures do not apply to Rev C.
