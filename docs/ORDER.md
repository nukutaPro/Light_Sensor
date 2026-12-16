# Light Sensor v3 rev C: how to order and build it

> Updated 2026-12-10. **Chosen route: 5 bare PCBs + a stencil from JLCPCB, parts for 1 board from
> LCSC (holder included), you solder 1 board by hand (hot air, low-temperature paste), program it with a Raspberry Pi
> Pico.** Nothing has been uploaded or ordered. The factory-assembly route is kept below (sections
> A1–A5) for comparison.

## 1. What to order

**Decision 2026-12-10: all parts from LCSC, one parcel, shipped together with the JLCPCB boards.**
Mouser, DigiKey and Farnell have the module cheaper (€8.5–9.5), but their shipping and VAT on a small
order cancel that out.

| where | what | upload / cart | estimate |
|---|---|---|---|
| **JLCPCB** | 5 PCBs: 4 layers, 1.6 mm, 25 × 34.2 mm | `../releases/v3-revC/Light_Sensor_v3_revC_gerbers.zip` | $2–8 |
| JLCPCB, same order | **SMT stencil**, top side only, non-framework, 0.12 mm thick | same Gerbers (it uses `F_Paste`) | about $3 (check the live price) |
| **LCSC** | all parts for 1 board (holder included) + minimum quantities + spare sensor and holder | `lcsc_cart_order.csv` (LCSC BOM tool: upload, or type the 11 numbers) | **$20.28** (+$15.54 for a 2nd module) |
| shipping | one parcel: in the JLCPCB checkout, choose to ship together with the LCSC order, if offered | | ≈ $15–30 (estimate) |
| **total** | | | **≈ $40–60** |

JLCPCB order-form settings: as in [A2](#a2-order-form-settings), but **no PCB Assembly**, and add the
stencil.

**Notes:**
- **Gerbers checked 2026-12-10 13:20:** re-exported from the current board; all 12 files are identical
  to the zip apart from timestamps.
- **Holder:** LCSC's data returned nothing for C5199422 today. If the cart refuses it, try C5213768
  (3034TR, the reel version). If both fail, any shop's Keystone 3034 will do; it is soldered last with
  the iron, so it can arrive later.
- **Module stock:** LCSC showed exactly **2** in stock. Order soon, and check the stock in the cart.
- The 4 extra bare boards are for a second try, or for v2.2-style experiments.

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
   - U2: pin 1 as on the silkscreen. Use the spare if one jumps away.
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

With a Raspberry Pi Pico as the debug probe: see [PROGRAMMING.md](PROGRAMMING.md) section 6.

---

# Alternative (not chosen): JLCPCB assembles 2 boards


> Prepared 2026-12-10. **Nothing has been uploaded or ordered.** The files are in `fab/`.
> Prices are estimates from published price lists; the real number is JLCPCB's quote after upload.

## A1. Files to upload (JLCPCB)

| file | what | where in the order form |
|---|---|---|
| `fab/Light_Sensor_v3_revC_gerbers.zip` | 4 copper layers, masks, silk, paste, outline, PTH + NPTH drill (mm) | "Add Gerber file" |
| `fab/Light_Sensor_v3_revC_BOM.csv` | 11 lines with LCSC numbers (J1 is bare pads, not listed) | PCB Assembly → BOM |
| `fab/Light_Sensor_v3_revC_CPL.csv` | positions and rotations of the 14 placed parts, top side | PCB Assembly → CPL |

Made by `kicad-cli` (Gerbers, drill) and a short script from the board's position export (BOM, CPL).
DRC on the order board: 0 errors, 0 unconnected (`drc/v3_order.json`).

## A2. Order form settings

**PCB**
- Layers 4, size auto (25 × 34.2 mm), **quantity 5**, thickness 1.6 mm, FR-4, green.
- Surface finish: **ENIG if it adds only a few dollars** (flat pads suit the module's 0.5 mm-pitch
  pads underneath). Otherwise lead-free HASL.
- Outer copper 1 oz, inner 0.5 oz, JLC's default 4-layer stack-up. No impedance control is needed:
  the antenna is inside the module and the RF tracks are about 1 mm long.
- Min via hole/diameter: **0.2 / 0.45 mm** (standard price). Via covering: tented.
- Mark on the board: **"Specify a location"**. The board has `JLCJLCJLCJLC` on the back, under the
  cell, away from the antenna corner.
- Panel: none (single board). Economic assembly does not need rails or fiducials.

**Assembly**
- **PCBA type: Economic. Side: top. PCBA quantity: 2** (JLC lets you assemble fewer boards than
  you order; the other 3 ship bare). Economic allows 2–50.
- Tooling holes: none, if the form asks.
- After the BOM/CPL upload, **check the placement preview** and fix any rotation:
  - U1: pin 1 marking at the module's top-left; the antenna corner is at the board's top edge;
  - U2: pin 1;
  - D1: the cathode mark (pad 1) on the right, away from R5;
  - BT1 and SW1 are symmetric.
  
  None of these footprints is in the JLC plugin's rotation table, so the CPL uses KiCad's rotations.
  JLC engineers also check it, but a minute in the preview avoids a wrong module.
- If a part shows "pre-order" or a minimum quantity: BT1 (Keystone 3034) is listed at JLC with a
  minimum of 26 (about $9). Accept it, or remove BT1 from the BOM and solder the holder yourself
  (two big tabs, easy).

## A3. Cost estimate: 5 PCBs, 2 assembled, JLCPCB Economic

| item | amount | source |
|---|---|---|
| PCB, 4 layers, 5 pcs | ≈ $2–8 (JLC "4-layer 50 × 50 mm 5 pcs $2" offer; undated) | quote |
| ENIG (optional) | $0–10 | quote |
| setup | $8.18 | JLC price page |
| stencil | $1.53 | JLC price page |
| extended-part loading (U1, U2, BT1, SW1) | 4 × $3.07 = $12.28 | JLC price page |
| X-ray of the module (LGA, pads underneath), 2 pcs | 2 × $1.64 = $3.28 (+$3.28 if U2 is also X-rayed) | JLC price page |
| solder joints, 2 × 87 | $0.28 | JLC price page |
| **parts for 2 boards** | **$33–43** | see below |
| **subtotal** | **≈ $61–90** | |
| shipping to the EU | ≈ $15–30 (estimate) | checkout |
| **total before VAT** | **≈ $75–120** | |

Parts for 2 boards (LCSC prices, 2026-12-10):

| part | 2 boards |
|---|---|
| U1 MGM240SA22VNA2, 2 × $15.54 | $31.08 |
| U2 OPT3004, 2 × $0.76 | $1.53 |
| BT1 holder, 2 × $0.36 (or 26 × $0.36 ≈ $9 if JLC needs a pre-order of its minimum) | $0.71–9.24 |
| SW1, 2–10 × $0.067 | $0.13–0.67 |
| 11 passives + LED, with JLC's spare parts | ≈ $0.15 |
| **total** | **≈ $33.6–42.7** |

**Stock warning:** LCSC showed only **2** MGM240SA22VNA2 on 2026-12-10, exactly what you need. If
they are gone, JLC buys the module through "global sourcing" (DigiKey/Mouser). That adds a fee and
about a week.

## A4. Can the parts cost come down?

The module is **93 %** of the parts cost: $31 of $34 for two boards. Everything else together is
about $2.5. So the only real lever is the module:

| option | saving for 2 boards | catch |
|---|---|---|
| keep MGM240SA22VNA2 | — | certified radio and antenna, firmware already planned. **Recommended for 2 boards** |
| bare EFR32MG24 chip + crystal + RF matching + PCB antenna | maybe $15–20 | a new RF design: matching network, antenna tuning, no certification. A full redesign and RF test equipment. Not worth it for 2 boards |
| a cheaper Zigbee module (EFR32MG21-based or TI CC2652-based, from Chinese module makers) | maybe $10–20 | new footprint, new placement and routing, different firmware. MG21 sleeps at several µA instead of about 1.3 µA, which shortens the coin cell's life noticeably. A candidate for a v4, not this order |
| buy the module yourself (DigiKey was about $10.71) and send it to JLC | about $9 | JLC's consignment costs a $10 minimum import handling fee plus your shipping to China: no saving at 2 pieces |
| solder BT1 and SW1 yourself | about $6 in loading fees (+ about $9 if the holder needs a pre-order) | you buy them elsewhere and pay that shipping, unless you add them to an LCSC order you place anyway |

The real saving is in the fees, and it's already done: single-sided Economic assembly costs about
$25 in fees instead of about $100.

## A5. Other vendors (checked 2026-12-10)

None of these publish a fixed price for this job. Their calculators need the Gerbers, and I didn't
upload them anywhere.

| vendor | what they publish | note |
|---|---|---|
| **JLCPCB** (China) | full price list (above) | the cheapest known; LCSC parts in-house |
| NextPCB (China) | "Free for 10pcs … turnkey PCB assembly", "New users: $30 off"; 4-layer prototypes in 48 h; DHL 2–4 days | conditions of the free assembly not stated; worth one quote |
| PCBWay (China) | "$29 free shipping for 1-20pcs assembly"; assembly 2 days–3 weeks | PCB and parts extra; VAT not included |
| Aisler (DE/NL) | price by board area, no setup fees, free worldwide shipping, sources parts itself | bare boards in multiples of 3 (so 6, not 5); 4-layer assembly takes longer than 9 business days |
| Eurocircuits (BE) | assembled prototype 1–5 pcs in 6 working days, stencil included, sources all parts | only from their calculator; standard thickness 1.55 mm (fine) |

My expectation (general experience, not a quote): the European services cost several times as
much for 2 assembled 4-layer boards, but they're faster door to door and include VAT and customs in
one invoice. The Chinese ones are cheaper. Delivered, they take about 1–2 weeks with DHL.

Sources:
- [JLCPCB assembly price](https://jlcpcb.com/help/article/pcb-assembly-price)
- [JLCPCB assembly capabilities](https://jlcpcb.com/capabilities/pcb-assembly-capabilities)
- [JLCPCB consignment](https://jlcpcb.com/help/article/how-to-consign-parts-to-jlcpcb)
- [JLCPCB 4-layer offer](https://jlcpcb.com/news/discount-on-quality-4-layer-pcbs)
- [JLCPCB holder C5199422](https://jlcpcb.com/partdetail/C5199422)
- [NextPCB](https://www.nextpcb.com/) and [its shipment page](https://www.nextpcb.com/shipment)
- [PCBWay](https://www.pcbway.com/)
- [Aisler boards](https://aisler.net/en/products/boards) and [Aisler assembly](https://aisler.net/en/products/assembly)
- [Eurocircuits PCB proto](https://www.eurocircuits.com/services/pcb-proto/)
