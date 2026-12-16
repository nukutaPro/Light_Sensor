# Light Sensor v3: placement plan (proposal, waiting for approval)

> **Superseded:** this is the rev A placement (two-sided). The current board is rev C, single-sided:
> see BOARD.md section 5.

Coordinates are KiCad board coordinates in mm (y grows downward). The board is
x 47.42 to 104.5 and y 137.7 to 160.5. The machine-readable plan is `scripts/placement.json`, applied by
`scripts/place.py`. It was tried on a scratch copy only. The v3 board itself has **not** been changed yet.

![proposal](images/v3/placement_proposal.png)

Compare with v2.2: `images/v2.2/v2.2_placement.png`.

## What fixes the layout before any choice is made

- **Board outline**: fixed.
- **U1, the BX0034 battery holder** (back side, 55 × 19.5 mm): it covers almost the whole back. Its two
  3.2 mm pegs at (63.3, 150) and (91.2, 150) are the board's only mounting holes, so U1 stays where it is
  (locked). Its through-hole terminals, **VBAT+ at (52.8, 150)** and **GND− at (101.7, 150)**, are also
  fixed obstacles on the top side. These four holes form a row across the middle (y = 150), so the top
  side splits into an upper band and a lower band.
- **IC2, the ESP32-C3-WROOM-02 module** (18 × 20 × 3.2 mm): the antenna has to overhang the top edge
  (the antenna keep-out zone). The module's courtyard must also stay clear of both pegs, which leaves
  x = 77.4 to 79.7 for its centre. Moving it up would break the 0.5 mm copper-to-edge clearance of pad 1.
  **IC2 therefore stays at v2.2's position (78.61, 145.30)**. That splits the board into a left area
  (x < 66), a band under the module (y > 153) and a right area (x > 88).
- Because of this, the overall split is the same as in v2.2: **power on the left, MCU in the middle,
  sensor on the right**. The battery's + terminal is on the left, and the sensor must be far from the
  charger and the LED. What changes is how each block is placed.

## Blocks and parts

### 1. USB input (top-left): J1, R2, R3, TP_5V

| part | where | why |
|---|---|---|
| **J1** USB-C | **left edge, facing left**, (51.0, 143.1), rot 270. *v2.2: top edge, facing up, 8 mm from the antenna* | The plug and cable leave to the left, about 20 mm from the antenna instead of right next to it (the v2.2 AI review asked to keep the antenna away from the USB connector). The receptacle sits 0.6 mm over the edge as the footprint intends, and nothing on the board is in the plug's way. Its pins end 0.9 mm from U1's + terminal |
| R2 / R3 (CC1 / CC2 5.1k) | (57.7, 140.2) / (57.7, 146.0), vertical | One above and one below J1's pin row. The gap between them (y 142–144) is left open for D+/D− to leave the connector |
| TP_5V | (60.2, 146.8) | On VBUS next to the connector |

### 2. Charger and regulator (bottom-left): IC1, C3, R4, C1, PS1, C2, D1, R1, TP_VBAT, TP_Stat

| part | where | why |
|---|---|---|
| **IC1** MCP73831 | (55.6, 154.1) | About 4 mm from the battery + terminal. The datasheet asks for the battery "as close as possible" to VBAT/VSS. It is the main heat source (up to about 0.6 W at 500 mA) and is about 45 mm from the sensor |
| C3 4.7µ (VDD input) | (60.1, 155.2) | 2.2 mm from VDD pin 4, same side |
| R4 2k (PROG) | (60.1, 152.7) | 2.2 mm from PROG pin 5 |
| **C1** 1µ (VBAT) | (54.4, 158.25), vertical | Shared cap: **2.2 mm** from IC1 VBAT and **2.3 mm** from PS1 VIN. v2.2 had it 5 mm from IC1 |
| **PS1** MIC5365 LDO | (57.6, 157.9) | Its input is VBAT, so it sits by the battery terminal and the charger. Small and cool |
| C2 1µ (VOUT) | (61.7, 157.7) | 2.2 mm from VOUT pin 5. +3.3V then goes into the In2 plane |
| D1 charge LED + R1 | (49.6, 153.0) / (49.6, 155.3) | At the left edge, where it can be seen. It is the light source farthest from the sensor (about 48 mm) |
| TP_VBAT, TP_Stat | (50.0, 150.2), (55.6, 151.2) | Next to the battery + terminal and the STAT pin |

### 3. MCU (middle): IC2, R5, C4, C5, R7, TP8, TP9, TP_EN, TP_3V3, TP_Boot

| part | where | why |
|---|---|---|
| IC2 ESP32-C3 | unchanged (see above) | Antenna overhangs the top edge |
| R5 10k, C4 100n, C5 1µ (EN RC) | stacked at x = 64.15, y 139–144 | Right next to EN pin 2 (68.9, 140.6), 0.28 mm from the module's courtyard. This matches the Espressif "R = 10 kΩ, C = 1 µF" EN delay |
| R7 100R (BOOT series) | (89.9, 140.2), vertical | Next to IO0 pin 18 (86.4, 139.1) |
| TP8 / TP9 (D+ / D−) | (89.6, 145.1) / (89.6, 146.7) | Directly in line with IO19 / IO18 (pins 14 / 13), so the test points add the shortest possible stubs to the USB pair (v2.2: 4 mm away) |
| TP_Boot | (91.7, 143.2) | Next to R7 |
| TP_EN, TP_3V3 | (75.8, 155.6), (75.8, 158.6) | In the band under the module, next to S1 and TP_GND, so they are easy to probe |

### 4. Light sensor (top-right): IC3, C6, R6, R8, TP_SDA, TP_SCL

| part | where | why |
|---|---|---|
| **IC3** VEML7700 | **(95.4, 145.0), rot 0** (pad row along x; body and window y 141.7–145.4). *v2.2: bottom-right corner, between S2 and the GND terminal* | The most open spot on the board. The nearest tall part, the ESP module (3.2 mm high), is 7 mm away, so it stays outside the sensor's field of view: a part h mm high shades a ±55° view only when closer than about 1.4·h = 4.6 mm. The buttons are 8 mm away and below, so a finger on BOOT doesn't shade it. It is 48 mm from LED D1, 40 mm from the charger and 10 mm from the module's RF shield. **Note:** its SamacSys footprint has **no courtyard**, so DRC can't check it. I checked its body outline by hand: at least 0.25 mm to its neighbours |
| C6 100n | (98.8, 147.5) | 2.1 mm from VDD pin 2, GND pad next to IC3's GND pin (as in the datasheet's application circuit) |
| R8 / R6 (SCL / SDA pull-ups) | (93.6, 140.1) / (93.6, 144.5), vertical | Between the module and the sensor, on the path of the I2C lines |
| TP_SCL, TP_SDA | (96.6, 139.3), (98.6, 139.3) | Along the top edge above the sensor. They are flat pads and don't shade it |

### 5. Buttons and ground probe (bottom band): S1, S2, TP_GND, labels

| part | where | why |
|---|---|---|
| S1 EN | (71.0, 157.3), **rot 0** | Under the module, reachable from the bottom edge. Turned 90° so its courtyard stays on the board. *In v2.2 the S1/S2 courtyards cross the bottom edge at 160.59 > 160.5* |
| S2 BOOT | (93.5, 157.2), rot 0 | Bottom-right, 8 mm below the sensor |
| TP_GND (1.5 mm) | (78.4, 157.3) | Middle of the board, between the buttons, for the scope ground clip |
| silk "EN" / "BOOT" | (71.0, 154.0) / (95.6, 154.0) | Moved with the buttons |

### 6. Fiducials

REF1 (49.2, 158.5) bottom-left, REF2 (82.2, 157.4) bottom-middle, REF3 (102.7, 139.5) top-right. They
are not in a line, and two of them are at opposite corners. Each has a 3.6 mm clear area.

## Checks on the trial copy

- KiCad DRC: **0 courtyard overlaps**. Errors: only v2.2's 4 J1 `hole_clearance` (footprint issue).
- Every courtyard (bounding boxes) is at least 0.25 mm from the next. The 11 test points and IC3 have no courtyard in their footprints, so for them I measured the whole footprint box instead.
- All parts on the top side; U1 on the back, as in v2.2.
- Decoupling, centre to centre: C3→IC1 VDD 2.2, C1→IC1 VBAT 2.2, C1→PS1 VIN 2.3, C2→PS1 VOUT 2.2,
  C6→IC3 VDD 2.1 mm (the copper gaps are 1.0 to 1.5 mm).
- **Silkscreen**: the reference texts still sit where the footprints put them, and some land on pads
  (v2.2 has 18 such warnings, the trial 24). After placement I will run `pcb-router silk` (it writes a
  copy with references moved off pads and the edge) and apply that copy only if its DRC is not worse.

## Decisions I need from you

1. **J1 moves to the left edge** (cable to the left, away from the antenna). This changes the enclosure.
   The alternative is to keep it at the top edge as in v2.2, with everything else as above.
2. **U1 treated as the fixed "mounting holes"** (locked).
3. **Power track widths.** The project has only the `Default` net class (0.2 mm). In v2.2 the power
   tracks were widened by hand (0.3 / 0.5 mm). pcb-router takes widths from the project's net classes,
   so I propose adding to the v3 `.kicad_pro` a **`Power` class: track 0.5 mm, clearance 0.2 mm,
   via 0.6/0.3, for `+5V`, `/VBAT`, `GND`, `+3.3V`**. The charge current is 500 mA with R_PROG = 2 kΩ.
   Plus a `USB` class for `/D+` `/D-`: 0.2 mm, pair gap 0.25, routed as a pair. This changes only the v3
   project file. Is it OK?

## Found in the schematic and datasheets (not changed, for your review)

- **C1 = 1 µF on VBAT**: the MCP73831 datasheet (§3.2) asks for "a minimum of 4.7 µF to ensure loop
  stability when the battery is disconnected". C1 is also the LDO input cap.
- **PS1 (MIC5365) EN pin 3 is not connected** (net `unconnected-(PS1-EN-Pad3)`, same in v2.2). For this
  family the EN pin usually must not float. I could not download the MIC5365 datasheet (Microchip
  refused), so **please check it**: if so, tie EN to VIN.
- **I2C pull-ups R6/R8 = 10 kΩ**: the VEML7700 datasheet proposes 2.2 k to 4.7 kΩ.
- **No local cap at the ESP32 3V3 pin 1.** It is fed from the In2 plane, and the nearest caps are C2 at the
  LDO (about 13 mm away) and C6 at the sensor. A 10 µF + 100 nF at pin 1 is common practice. There is
  room at about (64.2, 146) if you add one to the schematic.
