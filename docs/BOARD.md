# Light Sensor v3: board design notes

Rev C puts all components on the screen side of a 25 × 34.2 mm four-layer board. This keeps assembly to one side and leaves the back clear. Pair the device before mounting it.

See the [assembly guide](ORDER.md), [programming guide](PROGRAMMING.md) and [revision history](CHANGES.md). Electrical and optical performance still need bench testing.

## Contents

1. [The board at a glance](#1-the-board-at-a-glance)
2. [Board shape and size](#2-board-shape-and-size)
3. [Layer stack-up (4 layers)](#3-layer-stack-up-4-layers)
4. [Design rules and net classes](#4-design-rules-and-net-classes)
5. [Placement, part by part](#5-placement-part-by-part)
6. [The antenna area (MGM240S)](#6-the-antenna-area-mgm240s)
7. [Grounding and power](#7-grounding-and-power)
8. [Routing (pcb-router)](#8-routing-pcb-router)
9. [Vias](#9-vias) · [9.1 Why these via sizes and clearances](#91-why-these-via-sizes-and-clearances)
10. [Checks and results](#10-checks-and-results)
11. [Manufacturing notes (JLCPCB)](#11-manufacturing-notes-jlcpcb)
12. [Open points and risks](#12-open-points-and-risks)
13. [Project files](#13-project-files)
14. Programming: see [PROGRAMMING.md](PROGRAMMING.md)

---

## 1. The board at a glance

| | |
|---|---|
| Function | Zigbee sleepy end device that sees when the Comelit 6721W screen lights up |
| Size | **25.0 × 34.2 mm**, 1.6 mm thick (rev B 25.0 × 31.5; v2.2: 57.2 × 22.85 mm) |
| Layers | 4: F.Cu signals, In1.Cu GND, In2.Cu GND, B.Cu signals |
| Revision | **rev C** (2026-12-10): single-sided, standard-price vias, router run 8. Rev B: pull-ups above U2, red LED, run 7 |
| Front side (faces the screen) | **every part**: CR2032 holder BT1, MGM240S U1, sensor U2, caps, pull-ups, button SW1, LED D1, SWD pads J1. The holder keeps the board about 4.5 mm off the glass |
| Back side (faces the room) | no parts: copper, the GND pour and an "ANTENNA" silkscreen mark |
| Power | CR2032 straight to everything, no regulator (1.8–3.6 V parts) |
| Parts | 15 (14 assembled, J1 is bare pads) |
| Copper | 354.6 mm of track drawn by pcb-router, 71 vias (**0.45/0.2 mm**): 51 by the router + 20 GND stitching vias (v2.2: 393.8 mm, 28 vias) |
| Status | KiCad DRC **0 errors, 0 unconnected**, 2 warnings. Every net routed |
| Simulated | whole board in ngspice from the routed copper: [SIMULATION.md](SIMULATION.md). Firmware settings that follow from it: [FIRMWARE.md](FIRMWARE.md) |
| 3D | every part has a model ([13](#13-project-files)). The antenna is inside U1; its corner is marked "ANTENNA" on the back silkscreen ([6](#6-the-antenna-area-mgm240s)) |
| Assembly | one side, JLCPCB Economic PCBA: about $22 in fees per order (section 11) |

![routed layers](images/v3/v3_routed_layers.png)

*Rev C routed copper: front (all parts), back (mirrored, as seen from behind, no parts) and the inner GND plane.*

![3D front](images/v3/v3_3d_iso_front.png)

*Rev C in 3D: everything on the side that faces the screen.*

![placement](images/v3/v3_placement.png)

*Rev C placement with the ratsnest (connections still to route), seen from the front.*

## 2. Board shape and size

The size is set by three things that can't shrink: the coin cell, the antenna and (rev C) the parts
that used to hide on the other side of the cell.

- **Width 25.0 mm.** The Keystone 3034 holder is 23.8 mm across its solder tabs (courtyard
  ±11.9 mm). 25 mm leaves 0.6 mm of board past each tab, enough for the 0.3 mm copper-to-edge
  rule and the fab's routing tolerance.
- **Round bottom, R 12.5 mm around the cell centre.** It follows the holder's courtyard: the
  tightest corner of the courtyard is 12.2 mm from the centre. It is also the natural shape for a
  coin-cell device and has no sharp corners to catch on things.
- **Flat top with an 11.2 mm band above the holder** (top edge y 81.0 to the holder's courtyard at
  y 92.2). The MGM240S antenna must sit at a board edge with no metal near it (Silicon Labs DS §7.1,
  [section 6](#6-the-antenna-area-mgm240s)). The cell is a 20 mm metal can, so the antenna can't be
  over it: the module sits in this band, top-left. The module centre is 5.3 mm below the top edge:
  5.0 mm from the datasheet (1.5 mm from the module's edge to the copper keep-in edge) + 0.3 mm
  copper-to-edge clearance.
- **Height 34.2 mm** = 11.2 (band) + 10.54 (holder courtyard, top to cell centre) + 12.5 (cell
  centre to bottom edge). **Why 2.7 mm more than rev B:** with all parts on one side, the sensor
  group, J1, the button and the LED can't sit on the other side of the cell any more. They share
  the band with the module and its antenna area, and the band needs one more row (C1–C3 below the
  module). For a board this small the fab price does not change: JLCPCB prices any board up to
  50 × 50 mm the same (section 11).

## 3. Layer stack-up (4 layers)

| layer | use | thickness |
|---|---|---|
| F.Cu | signals + GND pour, sensor side | 35 µm (1 oz) |
| prepreg 7628 | εr ≈ 4.4 | 0.2104 mm |
| In1.Cu | **solid GND** | 15.2 µm (0.5 oz) |
| core | εr ≈ 4.6 | 1.065 mm |
| In2.Cu | **solid GND** | 15.2 µm |
| prepreg 7628 | | 0.2104 mm |
| B.Cu | signals + GND pour, module side | 35 µm |

This is JLCPCB's standard 1.6 mm 4-layer build (JLC04161H-7628), so it costs nothing extra.

**Why 4 layers and why GND / GND inside** (Rick Hartley's and Eric Bogatin's rule: every signal
layer next to an unbroken ground plane):

- **The radio wants a solid ground.** Silicon Labs asks for the module's ground pads tied
  straight to a solid plane with many vias (DS §7.1). Two inner GND planes, stitched together,
  give the module and its antenna loop the best ground there is on a board this small.
- **Every signal has its return right underneath.** F.Cu returns on In1, B.Cu on In2, each
  0.21 mm away. Loop area and so radiated noise and pickup are as small as they get. Nothing on
  this board is fast, but the radio's 2.4 GHz is next to everything, and short return paths keep it
  out of the sensor and I2C lines.
- **No power plane.** A power plane helps when many chips draw current. Here the whole board takes
  a few µA asleep and about 20 mA in short radio bursts, so a 0.3 mm VBAT track is plenty
  (section 7). A second ground plane is worth more than a power plane (Hartley's preferred
  4-layer stack: signal / GND / GND / signal, power routed).
- **Cost:** at JLCPCB a 4-layer board of this size costs only a few dollars more than a 2-layer
  one, and v2.2 was 4-layer already.

## 4. Design rules and net classes

Set in `Light_Sensor_v3.kicad_pro`, so KiCad's DRC and pcb-router use the same numbers.

| rule | value | why |
|---|---|---|
| copper clearance | 0.15 mm | the MGM240S pads are 0.35 mm at 0.5 mm pitch: **0.15 mm between pads**, so the rule can't be wider. JLCPCB makes 0.09 mm on 4-layer; 0.15 leaves margin |
| minimum track | 0.15 mm | same reason, plus margin over JLC's 0.09 mm |
| copper to board edge | 0.3 mm | JLC's minimum for routed (not V-scored) edges is 0.2 mm |
| via | 0.45 mm pad / 0.2 mm drill | see [section 9](#9-vias) and the full justification in [9.1](#91-why-these-via-sizes-and-clearances) |
| hole to hole | 0.25 mm | JLC minimum |

| net class | nets | track | why |
|---|---|---|---|
| Default | I2C, INT, SWD, BTN, LED, reset | **0.2 mm** | signals carry µA to 1 mA. 0.2 mm is easy to make, and it fits between the module's pad rows. Wider tracks would just take room |
| Power | VBAT, GND | **0.3 mm** | not for current but for **voltage drop and inductance in the radio burst**: 0.3 mm 1 oz copper is 1.6 mΩ/mm, so 20 mA through 20 mm drops 0.7 mV. That is nothing next to the CR2032's own 10–30 Ω, which is why C1/C2 exist (section 7). Inside the module's courtyard VBAT necks down to 0.2 mm (6.3 mm of it), because a 0.3 mm track can't pass between the 0.5 mm-pitch pads. GND has no long tracks: short 0.2 mm stubs from pads to vias, the rest is planes |
| RF | ANT_IN, RF_2G4IO | **0.2 mm** | Set to 0.3 mm first; the router could not leave the module's pin 5/6 at 0.3 mm (run 2), so 0.2 mm. Why that is fine: the two tracks are 1.2 and 1.3 mm long. λ at 2.44 GHz on this board is about 69 mm, so they are λ/50, far below the λ/20 (3.4 mm) where track impedance starts to matter. They act as plain connections, not transmission lines. For reference, over In1 a 0.2 mm track would be about 67 Ω and 50 Ω would need 0.36 mm (Hammerstad, εr 4.4, 0.21 mm prepreg). Under the antenna area there is no plane anyway (Fig 7.3 cut-out), exactly as in the Silicon Labs reference layout |

## 5. Placement, part by part

**Rev C: one side only.** Every part is on the front, the side that faces the screen. The back is
bare copper (GND pour, tracks), so JLCPCB assembles the board in one pass (section 11). What this
changes in use:

- **The holder is the tallest part** (about 4.2 mm with the cell). The board stands that far off the
  glass. A **foam ring (or a printed spacer) about 4.5 mm thick around U2** holds the board on the
  screen and keeps room light out of the sensor (R8). The sensor then sits about 4 mm from the glass.
  When the screen lights up there is plenty of light at that distance, but check the threshold on
  the real Comelit (12.5).
- **The button and the LED face the screen.** Pair the device first (press SW1, watch D1), then stick
  it on. To reset it later, take it off. The LED is 9 mm from the sensor and the foam ring sits
  between them, so the sensor does not see its own LED.
- **J1 (programming pads) is on the front too**, so you program the board before mounting it
  (PROGRAMMING.md).

| part | where (mm) | why |
|---|---|---|
| **BT1** CR2032 holder | centre of the round part (100, 102.75) | It sets the board shape. Its negative contact is a 17.8 mm copper pad on **F.Cu** (rev C). Its + tabs sit left and right at ±11 mm. With the holder on the front, the whole **B.Cu under the cell is free for tracks**: that is why rev C routed on the first run |
| **U1** MGM240S | top-left (91.4, 86.3), rotation 0 | Antenna corner (pins 1–6) at the **top edge**, outside the cell's footprint. Module edge 1.5 mm from the copper keep-in edge (DS §7.1). Its left edge is 0.6 mm from the board edge. That leaves the antenna area (to its right) as wide as possible: Fig 7.2 needs 7.4 mm. Mirror image of rev B's top-right placement, because the module now sits on the other side |
| **R4** 0 Ω | above pins 5/6 (92.0, 82.05) | Exactly where Fig 7.2 puts it: inside the cleared area M-D-A-K-L, between the 2G4IO and ANT_IN pins. Turned 180° so pad 1 (ANT_IN) faces pin 5 |
| **C3** 100 nF | (90.6, 91.1), right under U1's supply pins 28/30 | **About 1.5 mm from the pins.** In rev A/B it was 5.7 mm away, because the holder sat right under the module. The extra row fixes that (12.4) |
| **C1, C2** 22 µF | (93.4, 91.2), (96.9, 91.2) | In the same row below the module, on the path cell → caps → module. The burst current comes from them, not from the cell |
| **J1** TC2030-NL SWD pads | (103.05, 83.6), right of the antenna area | Its three holes go through the board, so they must stay off the cell's contact pad and out of the antenna cut-out: J1 sits between them |
| **R2, R3, R1** pull-ups | a column above U2, (103.6, 86.3 / 87.4 / 88.5), VBAT pad (1) on the left | Same idea as rev B: VBAT reaches the pads from the left, and the three signals leave U2's right-hand pins straight up into the pads' right side. No track has to cross another |
| **U2** OPT3004 | (103.3, 90.3) | In the middle of the band, away from the board edge, so a foam ring fits around it. 9 mm from the LED |
| **C4** 100 nF | (100.5, 89.95), next to U2 pin 1 (VDD) | Decoupling at the pin it serves (TI typical application) |
| **SW1** button | right (109.3, 89.4) | Room for a finger when the board is not yet mounted. Its courtyard clears the holder's and the board edge |
| **D1** red LED + **R5** 470 Ω | top-right corner (110.7 / 107.7, 82.7) | As far from U2 as the band allows. D1 is turned 180° so its anode (pad 2) faces R5 |

Clearances checked by KiCad DRC (`reports/drc/v3_revC_place.json`): **0 errors, no courtyard overlaps**.

## 6. The antenna area (MGM240S)

The MGM240S has a loop antenna inside the module. The **board copper around it is part of the
antenna**, so Silicon Labs gives an exact copper drawing (DS Rev 1.0 §7.1, Fig 7.1–7.3,
Table 7.1). It is in the board as KiCad rule areas, in board coordinates. In rev C the module is on the front,
so the drawing is used as printed. Rev A/B had the module on the back, so the drawing was mirrored.

| datasheet | in the board | what it does |
|---|---|---|
| Fig 7.2 area M-D-A-K-L | F.Cu rule area "ANT Fig7.2 area 1" (rev B: B.Cu) | no ground pour, no vias. Only the two RF tracks to R4 |
| Fig 7.2 area B-C-F-G-H-I-J-K | F.Cu rule area "ANT Fig7.2 area 2" | no copper at all (the triangle beside the module) |
| the copper left between them | F.Cu GND pour | the antenna's **ground loop**. It ties ANT_OUT (pin 2) to ground through a 0.3 mm strip along the top edge (DS Fig 5.2: ANT_OUT to GND) |
| Fig 7.3 red area L-K-J-I-H-G-E-M | B.Cu, In1.Cu, In2.Cu rule area "ANT Fig7.3 cut-out" | no copper, no vias, no parts on any other layer under the antenna |

#### Where is the antenna? (it is inside U1)

There is no antenna part and no antenna track to see, and that is by design. The MGM240S SiP
(here MGM240SA22VNA2) has its **antenna built into the module**, in its pin 1–6 corner. Silicon
Labs' FCC filing (FCC ID QOQ-GM240S) calls it a "partitioned ground loop antenna": a loop inside the
module that closes through the board's ground. That is why
the module, not the board, was chosen: no antenna to design, tune or certify. Silicon Labs has
already certified the module with that antenna.

What the board must do is let that antenna work. The antenna radiates against the board's ground,
so the **copper around the corner is part of the antenna**:

1. **Signal path.** RF_2G4IO (pin 6, the radio's output) goes through **R4 (0 Ω)** to ANT_IN
   (pin 5, the antenna's input). The tracks are about 1 mm long, on the module's own layer (F.Cu in rev C). R4 is the test
   point: lift it and solder a coax pigtail to measure conducted power.
2. **The cleared corner** (red hatch in the figure): no copper on B.Cu, In1 or In2 under the
   antenna (Fig 7.3), and only the two RF tracks on F.Cu (Fig 7.2 area 1). Copper there would
   detune the antenna and absorb its field.
3. **The ground loop** (F.Cu, orange in the figure): the strip of GND copper between the two
   cleared areas and along the top edge. It connects ANT_OUT (pin 2) to ground. Antenna current
   flows in it, so it is shaped exactly as Table 7.1 gives it.
4. **Stitching vias** along the board edge (18) and next to the cut-out diagonal (2) join the four
   ground layers, so the antenna sees one solid ground.

The **ANTENNA** outline on the back silkscreen identifies the corner to keep clear. It
shows in KiCad's 3D view and on the real board, so nobody puts metal, glue or a screw there. (Rev B
had it on the front, because its module sat on the back.)

![antenna corner](images/v3/v3_antenna.png)

*The antenna corner, drawn from the rev C board. Left: F.Cu, the module's own layer, with the
ground loop and the two Fig 7.2 areas. Right: B.Cu, with the Fig 7.3 cut-out. Yellow: the part of
the module that holds the antenna.*

| front (3D, rev C) | back (3D, rev C, mirrored) |
|---|---|
| ![](images/v3/v3_3d_antenna_front.png) | ![](images/v3/v3_3d_antenna_back.png) |

**How well it will work.** Silicon Labs specifies the radiated performance for this layout on a
board at least about 30 × 30 mm. This board is 25 × 31.5 mm, and the antenna sits at a short edge
(12.3), so expect a few dB less range than the datasheet. Simulation can't tell (SIMULATION.md 5):
**a range test with the real board is the check.**

Other datasheet points and how they are met:

- "Connect 2G4IO to ANT_IN through a 0 Ω resistor": R4. It also lets you measure conducted RF
  power by lifting R4.
- "Ground vias along the antenna loop and along the board edges": a ring of 18 GND vias about
  every 3 mm along the board edge, 2 along the antenna diagonal just outside the cut-out, and the
  router's vias at the module's ground pads (section 9).
- "Nothing (plastic, battery) within 0.5 mm of the antenna": the cell holder is more than 3 mm
  away. **The enclosure, tape, glue and the foam ring must also stay off the antenna corner.**
- Rev C puts the module on the screen side, about 3 mm from the glass (the holder sets the gap).
  Rev B had it about 1.6–2 mm from the glass through the board. The display's metal frame is
  about as close in both, so expect the same range. The range test (12.3) covers it.

## 7. Grounding and power

- **One ground**, no split. The radio, MCU and sensor all share it. Splitting ground on a board like
  this only makes the return paths longer (Bogatin: "ground is a return path, keep it continuous").
- **The four GND layers are joined by 36 GND vias** (every via goes through all four layers): 16 at
  GND pads (router) and 20 stitching vias along the edge and the antenna (section 9).
- **The cell's negative pad** (17.8 mm copper disc under the cell) is GND on F.Cu (rev C), tied to the
  planes with several vias.
- **VBAT** is a 0.3 mm track tree (53.0 mm in all, 4 vias) from the holder's + tab to C1/C2, the
  module, C3, the sensor and its pull-ups, and J1. It needs no plane: the load is tiny (section 3).
- **Why C1/C2 (2 × 22 µF) matter more than track width.** A CR2032 has 10–30 Ω inside, more when
  cold or nearly empty. A 20 mA radio burst through 15 Ω would pull the cell down 0.3 V, close to
  the module's brown-out. The 44 µF supply the burst instead and the cell refills them slowly
  between bursts. That is the reason they sit on the path from the cell to the module.

## 8. Routing (pcb-router)

The tracks were routed with **pcb-router** (commit 0abf470). The eight trials below show how placement and routing priorities affected connectivity.

### 8.1 What the router was told

| setting | value | why |
|---|---|---|
| signal layers | F.Cu, B.Cu | In1/In2 are the GND planes. Tracks on them would cut the planes that every signal returns on (section 3) |
| via | 0.4 / 0.2 mm (rev A/B), **0.45 / 0.2 mm (rev C)** | section 9 |
| fab limits | JLC: track 0.15, clearance 0.15, drill 0.2, no via-in-pad | so the router never makes something JLC charges extra for |
| RF nets | `ANT_IN`, `RF_2G4IO` only on the module's layer: B.Cu in rev A/B, **F.Cu in rev C** (`finish.net_layers`) | they run from module pins 5/6 to R4, on the module's side. A via in an RF line adds inductance and needs a hole in the antenna area, which Fig 7.2 forbids |
| region "P1" (Fig 7.2 M-D-A-K-L) | module's layer (rev C: F.Cu): only ANT_IN, RF_2G4IO may enter | the cleared antenna area may hold the two RF tracks and nothing else |
| region "LC" (Fig 7.3) | the other three layers (rev C: B.Cu, In1, In2): no net may enter | nothing on any other layer under the antenna |
| region "GND band" (run 4 on) | module's layer: a 1 mm strip under the antenna diagonal H-I, GND only | see run 4 below |
| VBAT | 0.3 mm, 0.2 mm inside U1's courtyard (`impedance` + `neckdown`) | section 4 |

Tool note: pcb-router's default regex for RF net classes crashes on Python 3.12 (a `(?i)` flag
inside a group). `"rf_classes": "(.*_)?RF(_.*)?"` in the config avoids it.

### 8.2 The eight runs

| run | change | what happened | lesson |
|---|---|---|---|
| 1 | first config, GND pours on all 4 layers | 30 → 9 open. 8 were GND pour islands, 1 was VBAT. The router was also trying to join the holder's two + tabs with a track | the footprints said "two pads" where the part has one piece of metal. Fixed with KiCad's `duplicate_pad_numbers_are_jumpers` on BT1 and SW1 |
| 2 | + a stage that drops plane vias first; RF and VBAT 0.3 mm | 9 open: ANT_IN, RF_2G4IO and VBAT could not leave the module at 0.3 mm. **No GND vias at all** | with GND pours on F.Cu and B.Cu, every GND pad already "touches GND", so the router saw no reason to drill to the planes |
| 3 | outer GND pours removed while routing (added back afterwards); RF class 0.2 mm; VBAT 0.3 mm with a neck-down in U1 | 14 GND vias placed, 2 open. With the pours back: 1 small B.Cu GND island at U1 pin 48 | pin 48 is the last pad before the antenna diagonal; the keep-out left it a 0.3 mm wedge of copper that signal tracks also used |
| 4 | outer pours 0.15 mm (board minimum); a 1 mm "GND only" band along the diagonal | island gone. **1 open: I2C_SCL** | the sensor end of SCL is closed in by other nets on F.Cu (8.3) |
| 5 | started from run 4, allowed to rip up the nets around SCL | same: I2C_SCL "enclosed" | not a router problem, a placement one |
| 6 | full re-route with a first stage for I2C_SCL, I2C_SDA, ALS_INT | **SCL routed**. Now the pull-ups' VBAT side (R1/R2/R3) is walled in by those tracks: 1 open | the pull-up column sits between U2 and every way out, so whichever nets go first close it off (8.3) |
| 7 | **rev B placement**: pull-ups moved above U2 (section 5); first stage = the three sensor nets + VBAT | **everything routed**. 2 GND pads left open, which the outer pours close: **0 unconnected** | the placement fix was the real fix (rev B) |
| 8 | **rev C**: every part on the front, vias 0.45/0.2 mm, rule areas moved with the module (Fig 7.2 → F.Cu, Fig 7.3 → B.Cu/In1/In2) | **everything routed on the first run**, 2 GND pads closed by the pours: **0 unconnected**. The router's decoupling check: "every cap at its pin" | with the holder on the front, B.Cu is free under the cell. **Kept run 8** |

Router time in total: about 40 minutes on 8 cores. Run 6 first crashed inside pcb-router (an explicit
`stages` list needs top-level defaults such as `window`); copying them from run 4's compiled config
fixed it.

### 8.3 Why F.Cu around the sensor was so full (rev A/B)

*History: in rev C the holder is on the front, B.Cu under the cell is free, and this problem is gone.*

Below y ≈ 91 mm the whole back is the cell holder, and the cell's **negative contact is a
17.8 mm copper disc on B.Cu**. No track can pass through it. Everything that reaches the sensor
(I2C, INT, VBAT, from the module at the top) must run on F.Cu, down the middle of the front. On top
of that, J1's three NPTH holes and the sensor itself take room. The router fans the I2C, INT and
VBAT tracks from U2 up to the right; SCL comes out of U2 last (pin 5, bottom right), behind the VBAT
loop that feeds the pull-ups. That is the "enclosed" in run 5. In run 6, routing the three sensor
nets first freed SCL, but their tracks now fence the pull-ups' VBAT pads off from the VBAT tree:
the same congestion with the roles swapped. It was a placement problem: rev B moved the column
above U2 and run 7 routed everything (section 5, 12.1).

### 8.4 What the router left that a human would touch up

From the router reports, none of it is a DRC problem:

- 7 segments at angles that are not 45° (ALS_INT, GND, I2C_SDA, SWCLK, nRESET) and 6 segments that
  could be merged with their neighbours. Cosmetic.
- 2 T-junctions in the middle of a VBAT segment. Electrically fine.
- GND stubs are 0.2 mm, not the class's 0.3 mm. They are 0.5–2 mm long, from a pad to its via, and
  carry the same current as the signal. Fine.

### 8.5 Outer GND pours

F.Cu and B.Cu are filled with GND wherever no track is (priority 0, 0.15 mm clearance, 0.15 mm
minimum width, thermal reliefs on pads). They are added after routing on purpose (run 2). They
shield the tracks, give the module's many GND pads a short path, and keep the copper balanced on
both sides of the board so it does not bow in reflow. The 0.15 mm values (not 0.2) are needed so
the pour can reach U1 pin 48 past the antenna keep-out.

## 9. Vias

| item | value | why |
|---|---|---|
| size | **0.45 mm pad, 0.2 mm drill** (rev C; rev A/B 0.4/0.2), through (all 4 layers) | JLCPCB's **standard-price** via: under 0.45 mm with a 0.2 mm drill costs extra. Still small enough to sit next to the module's 0.5 mm-pitch pads. Full justification: [9.1](#91-why-these-via-sizes-and-clearances) |
| count | **71**: 35 signal, 16 GND at pads (router), 20 GND stitching | v2.2 had 28 |
| via in pad | none | costs extra (filled and capped) and is not needed: nothing here is a BGA |
| tenting | covered by solder mask on both sides (board setup) | the cell lies over the back and the front lies on the screen: open vias could touch the cell's metal or collect dirt |

**Why 35 signal vias** although all parts are on one side: the module's signal pins face the left
board edge (0.6 mm away) and the top band is full of parts. So most nets drop to B.Cu, cross under the
band or the cell, and come back up: 2 vias per net. A via is about 1.4 nH and 2 mΩ (SIMULATION.md 1),
nothing measurable at these frequencies, and on JLCPCB vias are free. A via is about 1.4 nH and 2 mΩ (SIMULATION.md 1):
nothing measurable for signals in the kHz–MHz range.

**Why the GND vias matter.** Each GND via joins all four GND layers at that point. The planes are
only one ground at 2.4 GHz if they are joined at least every λ/20 to λ/10, i.e. every **3.4 to
6.9 mm** on this board. Rev C has 16 ground vias from routing and 20 additional stitching vias.

- **edge ring:** 18 vias 0.9 mm inside the board edge, about every 3 mm. They tie the four planes
  together where the board's edge radiates;
- **antenna diagonal:** 2 vias just outside the Fig 7.3 cut-out (DS 7.1: GND vias along the loop).

How they were placed: candidates on that pattern; drop any in a pad, on the cell's contact disc, too
close to a track of another net or to J1's holes; then KiCad DRC, which dropped 1 more (it was inside
the antenna rule area). The right side next to the module has none, because the module's pads and
their router vias already fill it.

### 9.1 Why these via sizes and clearances

Rev C uses a 0.45 mm pad with a 0.20 mm drill. Increasing the pad from 0.40 mm kept the via in the standard price tier at the time of design. A 0.60 mm pad would leave less routing space near the module’s 0.50 mm pitch.

If KiCad reports widespread clearance or via errors, reopen the project and check its saved design rules. The default 0.50 mm via and 0.30 mm drill limits exceed the dimensions used on this board.

Every value checked against JLCPCB's published capabilities for multilayer boards
([jlcpcb.com/capabilities/pcb-capabilities](https://jlcpcb.com/capabilities/pcb-capabilities), read 2026-12-09):

| rule | this board | JLCPCB multilayer | why this value |
|---|---|---|---|
| via drill | **0.2 mm** | min 0.15 mm; "preferred min. via hole 0.2 mm" | the preferred minimum: no special process. Smaller would let the via sit closer to the 0.5 mm-pitch pads but costs more |
| via pad | **0.45 mm** (rev C) | min 0.25 mm; pad ≥ drill + 0.1 mm (0.15 preferred); **< 0.45 with a 0.2 drill costs extra** | 0.45 = drill + 0.25 mm. The smallest pad at standard price |
| clearance (copper to copper) | **0.15 mm** | min 0.09 mm (1 oz); pad to track min 0.1 mm | set by the MGM240S: pads 0.35 mm at 0.5 mm pitch leave **0.15 mm between neighbouring pads**, so the rule can't be wider. 0.15 is 1.7× JLC's minimum |
| track width | **0.15 mm** min (signals 0.2, power 0.3) | min 0.09 mm | 0.15 only where VBAT and signals leave the module between its pads; all other tracks are 0.2 or 0.3 (section 4) |
| via hole to track | 0.2 mm (`min_hole_clearance`) | 0.2 mm | equal to JLC's minimum |
| hole to hole | 0.25 mm | via 0.2 mm, pad holes 0.45 mm | above the via figure; the only pad holes are J1's NPTH, far apart |
| copper to edge | **0.3 mm** | 0.2 mm (routed edge) | 0.1 mm margin for routing tolerance. The pours keep this too |
| silkscreen | text ≥ 0.8 mm, lines 0.12–0.15 mm | text ≥ 1.0 mm, lines ≥ 0.15 mm | **below JLC's recommendation.** 4 reference texts are 0.8 mm and the stock footprints draw 0.12 mm lines; they may print faint. Cosmetic, for a production version (12.11) |

**The price point.** JLC: "0.2 mm or 0.25 mm hole size with via diameter less than 0.45 mm
will cost more." Rev A/B's 0.4/0.2 via was in that band. **Rev C uses 0.45/0.2, the standard-price
via.** It was routed with that size from the start (run 8), not swapped afterwards.

The router was given the same numbers as KiCad (`fab` in the route config: track 0.15, clearance
0.15, drill 0.2, no via-in-pad), so it never produced copper that KiCad's DRC would reject.

## 10. Checks and results

See the [ERC and DRC reports](reports/) for the recorded checks. Intermediate router logs are omitted.

| check | file | result |
|---|---|---|
| ERC (schematic) | `reports/erc/v3_erc.json` | 0 violations |
| DRC after placement | `reports/drc/v3_place.json`, `v3_place2.json` | 0 errors, 26 warnings, 30 → 28 unconnected (no copper yet) |
| DRC after routing | `reports/drc/v3_routed.json` | 0 errors, 24 warnings (23 silkscreen), 1 unconnected |
| DRC run 6 | `reports/drc/v3_run6_routed.json` | 0 errors, 25 warnings (23 silkscreen, cleared by `pcb-router silk`), 1 unconnected |
| DRC run 7 (rev B) | intermediate check | after pours: 0 errors, 0 unconnected, 28 warnings (silkscreen); after `pcb-router silk`: 5 warnings |
| DRC final, rev B | `../ecad/history/v3_revB_final.kicad_pcb` | 0 errors, 2 warnings, 0 unconnected |
| DRC rev C placement | `reports/drc/v3_revC_place.json` | 0 errors, no courtyard overlaps, 36 silk warnings (cleared by `pcb-router silk`) |
| DRC run 8 (rev C) | intermediate check | after pours: 0 errors, 0 unconnected; after silk: 5 warnings |
| **DRC final, rev C** (zones refilled, all severities) | `reports/drc/v3_final.json` | **0 errors, 2 warnings, 0 unconnected**. All 71 vias 0.45/0.2 |
| schematic parity | `reports/drc/v3_final_parity.json` | 0 missing or extra parts. 26 pads on 11 nets differ by a leading "/" (the schematic's local-label names, see 12.8); 15 empty description/note fields |
| pcb-router DFM | `pcb-router dfm` | 0 blockers. 4 assembly risks: no fiducials (top, bottom), full paste on the holder's + tabs (11) |
| pcb-router layout rules | intermediate check | 0 courtyard overlaps, 0 slivers, 0 vias too close to other nets. C3 5.7 mm from U1 pin 30 (limit 3 mm), C1/C2 9.3/10.0 mm (limit 8 mm): 12.4 |
| copper statistics | `reports/drc/v3_copper_stats.txt` | track length per net and layer, vias per net |
| ERC after the LED change | `reports/erc/v3_erc.json` | 0 violations |
| **electrical simulation, rev C** | `SIMULATION.md`, model results | I2C 91–100 ns rise at 400 kHz as routed; supply impedance at U1 at 100 MHz 4 × lower than rev B (C3 closer); radio bursts fine at 0 dBm, brown-out at +10 dBm on a cold, aging cell (firmware F1); red LED 1.0–2.1 mA; about 4 years on a CR2032 |

The 2 warnings left are `lib_footprint_mismatch` on J1 and BT1: the board's copy of the footprint
differs from KiCad's library copy (J1: KiCad 10's library entry differs from the one placed; BT1:
its reference text was moved). Review these differences before updating footprints.

## 11. Manufacturing notes (JLCPCB)

The [fabrication files](../ecad/gerbers/) include plated and non-plated drill files. The cost comparison below uses December 2026 estimates.

- **Stack-up:** JLC04161H-7628, 1.6 mm, 1 oz outer, 0.5 oz inner. Pick that one in the order form,
  or the stated thicknesses in section 3 don't hold.
- **Single-sided assembly (rev C), JLCPCB Economic PCBA.** All parts are on the front. JLCPCB only
  assembles two-sided boards through **Standard PCBA**, with bigger fees and a 70 × 70 mm minimum
  board, so a board this small would need a panel or rails. Fees per order as published by JLCPCB
  ([PCBA price page](https://jlcpcb.com/help/article/pcb-assembly-price), updated Oct 22, 2026; they
  change, check the quote):

  | fee | rev C: one side, Economic | rev A/B: two sides, Standard |
  |---|---|---|
  | setup | $8.18 | $51.12 (double-side) |
  | stencil | $1.53 | $16.42 (double-side) |
  | feeder loading | $3.07 × 4 extended parts (U1, U2, BT1, SW1) = $12.28; basic parts free | $1.53 × every unique part (11) = $16.83 |
  | fixtures | none | $16.42 (1–29 pcs) |
  | panel / rails | not needed (Economic: from 10 × 10 mm) | needed (Standard: from 70 × 70 mm), more PCB area |
  | **total fees** | **≈ $22** | **≈ $101** + panel |

  Not included, the same for both: the parts (the MGM240S is most of it), the PCB, the per-joint
  fee (about $0.16 per board) and shipping.
- **PCB:** 4 layers, 25 × 34.2 mm. For JLCPCB the price of a board this small is set by its layer
  count and quantity, not its size (anything up to 50 × 50 mm costs the same), so the 2.7 mm more
  height costs nothing. Going down to 2 layers would save a few dollars per order. It would cost the
  solid ground under the module's antenna loop and every signal's return path (section 3), so it
  stays at 4.
- **MGM240S by global sourcing.** LCSC had only 2 in stock. Global sourcing adds lead time and a
  fee; alternatively, consign modules.
- **Fiducials and rails:** none. Economic PCBA does not need them ("not necessary"); Standard would.
- **Holder paste:** the + tabs get 100 % paste on 1.27 × 5.08 mm. pcb-router suggests a windowpane
  stencil so the holder does not float. KiCad's stock footprint has one full opening; leave it unless
  JLC's DFM review comments.
- **J1 (TC2030-NL):** no part, just pads and three 0.99 mm NPTH holes. Out of the BOM
  (`in_bom no`).
- **Vias:** 0.45/0.2 mm, JLC's standard-price via (9.1). In the order form, leave the via option at the standard setting.
- **Antenna corner:** no copper on any layer in the Fig 7.3 area. The order needs no special
  setting; keep the enclosure 0.5 mm away from that corner (section 6).

## 12. Open points and risks

### 12.1 VBAT to the I2C pull-ups (done in rev B)

Rev A left one connection open: VBAT to the pull-ups R1/R2/R3, and in runs 4–5 I2C_SCL instead.
Without it the I2C bus can't work (SIMULATION.md, rev A). **The pull-up column
moved above U2** (section 5), then **router run 7**. Everything is routed and DRC shows
0 unconnected. The simulation of the routed rev B copper gives clean 400 kHz I2C (SIMULATION.md 3.3).

### 12.2 Ground stitching vias (done)

Rev C has 18 stitching vias around the perimeter and two along the antenna diagonal (section 9).

### 12.3 The antenna is at a short edge, near a corner

Silicon Labs prefers the middle of a long edge with ground on both sides. This board's antenna
edge is the 25 mm top. Expect some loss of range against the datasheet figures. **Test the range**
in place, behind the Comelit, before building more.

### 12.4 Decoupling distances (fixed in rev C)

Rev A/B: C3 was 5.7 mm from U1's supply pins, C1/C2 9–10 mm, because the holder sat right under the
module. Rev C has a row for them below the module: C3 is about 1.5 mm from pins 28/30, and the
router's decoupling check reports "every cap at its pin".

### 12.5 Light-sensing through the screen gap (rev C: 4 mm gap)

In rev C the holder keeps U2 about 4 mm from the glass. **An opaque foam ring about 4.5 mm thick,
about 8 mm across the hole, around U2** seals out room light and holds the board on the screen.
It must stay off the antenna corner (top-left). Test the threshold on the real Comelit
(REQUIREMENTS open question 1).

### 12.6 Interrupt line current

ALS_INT has a 100 kΩ pull-up (R3): 30 µA at 3 V while the OPT3004 holds it low. If the firmware leaves the
interrupt latched, that alone is more than the whole sleeping board. Firmware must clear it
promptly (or use the non-latched mode).

### 12.7 Two-sided assembly cost (done: rev C is single-sided)

SW1 and D1 face the monitor to keep assembly single-sided. Pair the board before mounting it.

### 12.8 Net names "/X" (schematic) versus "X" (board)

The board was generated from the netlist with plain names. If you run KiCad's "Update PCB from
Schematic", nets such as SWDIO become /SWDIO. Copper stays connected; the RF net-class pattern
already accepts both. External routing configurations may need `^/?` in its net regexes.

### 12.9 LED D1 (done in rev B)

Rev A's KT-0603G is an emerald-green InGaN LED: Vf 2.6–3.1 V at 5 mA. Through R5 (1 kΩ) from a
2.4–3.0 V cell it got only 0.05–0.64 mA. **D1 = KT-0603R red (LCSC C2286, basic
part), R5 = 470 Ω (C25117)**. Same footprints, so only the schematic and the part fields changed.
Simulated: 2.1 mA at 3.0 V, 1.0 mA at 2.4 V (SIMULATION.md 3.5).

### 12.10 Zigbee TX power on a coin cell (firmware: see FIRMWARE.md)

At +10 dBm (23.4 mA) a half-empty, cold CR2032 pulls VDD below the module's 2.2 V DC-DC limit, and a
near-empty one collapses (SIMULATION.md 3.1). At 0 dBm it stays ≥ 2.44 V. **TX power
0 dBm**, recorded with the other firmware settings in [FIRMWARE.md](FIRMWARE.md) (F1–F6). No board
change.

### 12.11 Before a production order

- Silkscreen: reference texts to 1.0 mm and lines to 0.15 mm (9.1).
- Refill zones, run DRC and inspect both drill files in a Gerber viewer.

## 13. Project files

Open the [KiCad project](../ecad/Light_Sensor_v3.kicad_pro) to load the board rules and local libraries. The [schematic PDF](Light_Sensor_v3_schematic.pdf) is available for reference.

Use the [routed PCB](../ecad/Light_Sensor_v3.kicad_pcb) as the starting point for changes. The original generation scripts and router configurations are not included. After editing, regenerate the Gerbers and drill files together. Check the [mechanical models](../build/) against the new board before printing the enclosure.
