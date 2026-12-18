# Light Sensor v3 rev C: how to order and build it

This example covers five bare boards, a top stencil and parts for one prototype. Prices are estimates from 10 December 2026. Check stock, minimum quantities, shipping and taxes before ordering.

## 1. Fabrication and parts

Download the repository and zip the **contents** of [ecad/gerbers](../ecad/gerbers/). Include the four copper layers, masks, silkscreen, paste, outline and both PTH and NPTH drill files. The separate top-level gerbers directory lacks the loose drill files.

Check the board outline and holes in the manufacturer's preview. Use these settings for the bare boards and leave PCB assembly disabled.
- Layers 4, size auto (25 × 34.2 mm), **quantity 5**, thickness 1.6 mm, FR-4, green.
- Surface finish: **ENIG if it adds only a few dollars** (flat pads suit the module's 0.5 mm-pitch
  pads underneath). Otherwise lead-free HASL.
- Outer copper 1 oz, inner 0.5 oz, JLC's default 4-layer stack-up. No impedance control is needed:
  the antenna is inside the module and the RF tracks are about 1 mm long.
- Min via hole/diameter: **0.2 / 0.45 mm** (standard price). Via covering: tented.

| where | what | upload / cart | estimate |
|---|---|---|---|
| **JLCPCB** | 5 PCBs: 4 layers, 1.6 mm, 25 × 34.2 mm | ZIP created above | $2–8 |
| JLCPCB, same order | **SMT stencil**, top side only, non-framework, 0.12 mm thick | same Gerbers (it uses `F_Paste`) | about $3 (check the live price) |
| **LCSC** | all parts for 1 board (holder included) + minimum quantities + spare sensor and holder | `lcsc_cart_order.csv` (LCSC BOM tool: upload, or type the 11 numbers) | **$20.28** (+$15.54 for a 2nd module) |
| shipping | one parcel: in the JLCPCB checkout, choose to ship together with the LCSC order, if offered | | ≈ $15–30 (estimate) |
| **total** | | | **≈ $40–60** |

Use the [shopping list](lcsc_cart_order.csv) for purchase quantities and the [BOM](BOM.md) for placement. Check availability of U1 and BT1 first. Keystone 3034TR is the reel version of the 3034 holder. Order a CR2032 separately.

## 2. Hand assembly (one board)

Everything is on the front. Low-temperature paste (Sn42Bi58, melts at about 138 °C) is gentle on
the parts. Its joints are more brittle than SAC, which is fine for a board that sits on a screen.

1. **Clean** the board (isopropyl alcohol). Tape the board down and align the stencil on its pads;
   tape it too. Use a spare bare board or two as a frame around it so the stencil lies flat.
2. **Paste** in one pass with a card or squeegee. Lift the stencil straight up. Check the module's
   52 pads: every one has a neat deposit, with no bridges.
   - The holder's centre disc gets no paste (the stencil has no opening there). It is the cell's
     contact.
   - J1 gets no paste: its pads stay bare for programming.
3. **Place:**
   - U1 (module): pin-1 mark at the top-left, the antenna corner at the board's top edge.
   - U2: pin 1 as on the silkscreen.
   - C1–C4, R1–R5.
   - D1: cathode (pad 1) on the right, away from R5.
   - SW1.
4. **Reflow with hot air:**
   - Preheat the whole board from a distance first: it has 4 copper layers and big ground pours, which
     soak up heat.
   - Then go around the module with low airflow, so the 0402s don't blow away, until all its pads wet.
     The module self-centres when the paste melts.
   - Then do U2, and the rest.
   - Don't press on the module.
5. **Iron:** the holder BT1 (two big tabs; a wide tip, some flux). Check there are no bridges on the
   module's visible edge pads, with a loupe.
6. **Before any power:**
   - With a meter, check VBAT to GND (J1 pad 1 to pad 5): it must not be a short (more than a few kΩ).
   - SWDIO/SWCLK must not be shorted to GND.

## 3. Programming

Build the firmware and follow the [SWD guide](PROGRAMMING.md). The Pico option is experimental. Pair and test the board before attaching it to the monitor.

## 4. Factory assembly option

For a factory build, request top-side assembly. Generate the assembly BOM and placement file from the same KiCad revision as the Gerbers. These exports are not included. The shopping list includes spares and cannot serve as a placement BOM.

Exclude J1, which consists of bare pads. Check all 14 fitted parts in the placement preview against the [board drawing](BOARD.md#5-placement-part-by-part), especially U1 and U2 pin 1, D1 polarity and the holder orientation. See the [cost comparison](BOM.md) for the original two-board assembly estimate.
