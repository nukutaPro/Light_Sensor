# Baseline: Light Sensor v2.2 (manual layout)

Measured on 2026-12-09 on a **temporary copy** of `/home/nikita/kicad/Light_Sensor_v2.2/`
(the original was only read). Tools: KiCad 10.0.8 (`kicad-cli`, pcbnew python).

## Board

| item | value |
|---|---|
| Board outline (Edge.Cuts) | 57.2 × 22.85 mm rectangle, (47.4, 137.7) to (104.55, 160.5) |
| Copper layers | 4: F.Cu (signal), In1.Cu (GND zone), In2.Cu (+3.3V zone), B.Cu (signal) |
| Signal layers that carry tracks | F.Cu, B.Cu |
| Mounting holes | none as separate footprints. The only mechanical holes are the two 3.2 mm NPTH pegs of the battery holder U1 (63.3, 150.0) and (91.2, 150.0), plus the two 0.65 mm pegs of the USB-C J1 |
| Parts (footprints) | 37: 23 from the schematic, plus 11 test points and 3 fiducials that exist only on the board |
| Sides | both: U1 (BX0034 battery holder, 55 × 19.5 mm courtyard) on the back, everything else on the top |
| Pads | 115 |
| Nets | 28 named nets (12 of them single-pad `unconnected-*` nets); 16 nets with 2 or more pads |
| Connections (pad-to-pad, sum of pads−1 per net) | 78 |
| Net classes | only `Default` (track 0.2 mm, clearance 0.2 mm, via 0.6/0.3 mm). Power tracks were widened by hand |
| Title-block revision (board) | empty (the schematic says `2.2-AI`) |

## Copper

| item | value |
|---|---|
| Track segments | 191 |
| Total track length | **393.8 mm** (F.Cu 268.9 mm, B.Cu 124.9 mm) |
| Track widths used | 0.2 mm × 167 segments, 0.3 mm × 17, 0.5 mm × 7 |
| Vias | **28** |
| Zones | GND on In1.Cu, +3.3V on In2.Cu (whole board) |

## KiCad DRC (`kicad-cli pcb drc --severity-all`, same result with `--refill-zones`)

| item | count |
|---|---|
| Errors | **4**: `hole_clearance`, all four between the J1 GND pads A1/A12/B1/B12 and J1's own NPTH pegs (0.194 mm < 0.25 mm). This is a footprint/library issue, not routing |
| Warnings | **179**: text_height 56, text_thickness 56, lib_footprint_mismatch 19, lib_footprint_issues 18, silk_over_copper 18, silk_overlap 6, silk_edge_clearance 4, mirrored_text_on_front_layer 2 |
| Unconnected items | **12**: the 10 signal/rail test points (TP_5V, TP_VBAT, TP_3V3, TP_Stat, TP_SDA, TP_SCL, TP8, TP9, TP_EN, TP_Boot) sit next to their tracks but are not joined, and IC2 pad 9 (GND_1) → GND via → TP_GND are open |

Schematic parity (`--schematic-parity`, for information): the 14 board-only parts (11 TPs, 3 fiducials)
are `extra_footprint`. There are 13 `net_conflict` items because the schematic and the board name
IC1/IC2 the other way round in some net names (`Net-(IC2-PROG)`, `unconnected-(IC1-IO…)`). These are
naming differences, and the connectivity is the same.

## Images (copper per layer, with the board outline)

`images/v2.2/`: `v2.2_F_Cu.png`, `v2.2_In1_Cu.png`, `v2.2_In2_Cu.png`, `v2.2_B_Cu.png` (and the `.svg`
sources), plus `v2.2_top_bottom_silk.png` (F.Cu + B.Cu + top silkscreen).

![F.Cu](images/v2.2/v2.2_F_Cu.png)
![B.Cu](images/v2.2/v2.2_B_Cu.png)
