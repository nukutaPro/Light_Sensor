# Light Sensor v3 against v2.2

The [v2.2 baseline](BASELINE-v2.2.md) used manual routing. The [Rev C board](BOARD.md) used pcb-router. Both layouts were checked with KiCad 10.0.8 at all DRC severities.

> **They are not the same circuit.** v3 was redesigned from the requirements (`REQUIREMENTS.md`):
> Zigbee on a coin cell instead of ESP32-C3 with USB-C and a LiPo charger. So the table compares two
> boards that do the same job, not two layouts of one netlist. Router-vs-human conclusions are
> in the last section, with that limitation.

## Numbers

| | v2.2 (manual) | v3 (pcb-router) | note |
|---|---|---|---|
| Outline | 57.2 × 22.85 mm rectangle | 25.0 × 31.5 mm, round bottom | |
| Board area | 1307 mm² | **≈ 720 mm² (55 %)** | `REQUIREMENTS.md` hoped for about 20 %. The antenna band above the cell holder costs 8.5 mm of height (BOARD.md §2) |
| Copper layers | 4 (In1 GND, In2 +3.3V) | 4 (In1 GND, In2 GND) | v3 has no 3.3 V rail: everything runs from the cell |
| Parts on the board | 37 (23 from schematic + 11 test points + 3 fiducials) | **15** (14 assembled) | |
| Assembly sides | 1 (+ the holder on the back) | **2** | v3 costs a second assembly setup (BOARD.md §11) |
| Nets with 2+ pads | 16 | 14 | |
| Connections (pads − 1, per net) | 78 | 45 | |
| Track length | 393.8 mm | **354.6 mm** (F.Cu 159.3, B.Cu 195.4), rev C | shorter in total, but **longer per connection: v3 7.9 mm, v2.2 5.0 mm**. v3's module and sensor sit on opposite sides of a 20 mm cell, so most nets go around it |
| Track widths | 0.2 / 0.3 / 0.5 mm, widened by hand, one net class | 0.2 / 0.3 mm from 3 net classes | |
| Vias | 28, 0.6/0.3 mm | **71**, 0.45/0.2 mm (JLC standard price): 35 signal, 16 GND by the router, 20 GND stitching | more vias in v3: U1 and the sensor sit on opposite sides, so 8 nets must change sides |
| DRC errors | 4 (J1 USB-C footprint hole clearance) | **0** | |
| DRC warnings | 179 (112 silkscreen text size) | **2** (library-copy mismatches) | |
| Unconnected | 12 (test points not joined, 1 GND pad) | **0** (rev B and C) | rev A had 1 open; fixed by moving the pull-ups (BOARD.md §12.1) |
| Ground stitching | 11 GND vias, no pattern | 36 GND vias: a ring about every 3 mm along the edge + 2 at the antenna diagonal | |
| Assembly | not compared | rev C: one side, JLC Economic PCBA, ≈ $22 fees per order | rev A/B were two-sided: Standard PCBA, ≈ $101 |
| RF | ESP32-C3 | MGM240S, Silicon Labs keep-outs from DS Table 7.1 as rule areas on all 4 layers | |
| Time to route | not recorded | 8 router runs, about 40 min of computing, plus configuration changes and two placement changes | |
| Simulated | no | whole board in ngspice from the routed copper (SIMULATION.md) | found 3 design issues the DRC can't see |
| 3D models | (not checked) | every part | |

The v3 numbers come from `reports/drc/v3_final.json` and `reports/drc/v3_copper_stats.txt`; the v2.2 numbers from
`BASELINE-v2.2.md`.

## What the router did well

- **No DRC errors from its copper**, in any of the 8 runs. Every run's result was checked with
  KiCad's own DRC before it was written.
- **Kept the rules it was given:** RF tracks only on B.Cu and only inside their allowed area;
  nothing in the Fig 7.3 cut-out; VBAT 0.3 mm with a neck-down only inside the module.
- **Less copper in total** (354.6 against 393.8 mm). Per connection it is longer (7.9 against
  5.0 mm), and that comes from component placement (module and sensor on opposite sides of the cell),
  not from the router.
- **Silkscreen:** `pcb-router silk` cleared all 23 silk warnings in one step.
- **Honest reports:** every open net came with a reason (congestion, enclosed, copper) and a
  picture.

## Where it needed help, or did not get there

- **It could not route around a bad placement.** Run 4 left I2C_SCL open; run 6 (sensor nets
  first) routed SCL but fenced off the pull-ups' VBAT. The router named the cause correctly each
  time. The fix was a part move (rev B: the pull-up column above U2), which is outside what it may
  do. After that move, run 7 routed every net on the first try. Run 8 did the same for the
  single-sided rev C.
- **Ground pours and plane vias:** with GND pours on the outer layers it placed no plane vias at all
  (run 2). Adding the outer pours after routing restored the plane connections.
- **Holder contacts:** the first run joined the two positive tabs with a redundant track. The footprint now marks them as internally connected.
- **Ground stitching:** 20 additional vias connect the planes around the board edge and antenna (BOARD.md §9).
- **Tool bug:** its default RF regex crashed on Python 3.12; worked around in the config.
- Small cosmetics a human would tidy: 7 off-45° segments, 2 T-junctions, 6 mergeable segments.

## Interpretation

Rev C has less total track length and more vias than v2.2. The different circuits and placement limit what those figures say about routing quality. The clearest result came from moving the pull-ups. Run 7 connected every net after that change, and run 8 repeated the result with all parts on one side.
