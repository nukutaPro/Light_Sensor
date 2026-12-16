# Light Sensor v3 rev C: bill of materials and order cost

> Draft for comparison, **not an order**. Prices were checked on 2026-12-10 and change daily.
> Before ordering, confirm them in JLCPCB's quote tool.
> The machine-readable list is `bom/v3_bom.csv`.
> **For the order you asked for (5 PCBs, 2 assembled), see [ORDER.md](ORDER.md): about $75–120 delivered.**

## 1. BOM (one board)

Sources:
- **Unit prices and stock:** LCSC's own product-detail data, fetched 2026-12-10, in USD.
- **BT1:** its price comes from a web-search snippet of the LCSC page, because LCSC's product data
  returned nothing for C5199422.
- **JLC class "Basic":** read from the JLCPCB part pages. For U1, U2, BT1 and SW1 the class is
  assumed to be "Extended": the pages didn't show it.

| ref | qty | part | MPN | LCSC | JLC class | $ each @1 | $ each @10 | $ per board | LCSC stock |
|---|---|---|---|---|---|---|---|---|---|
| U1 | 1 | Zigbee module | Silicon Labs MGM240SA22VNA2 | [C6300803](https://www.lcsc.com/product-detail/C6300803.html) | Extended* | 15.54 | 15.17 | **15.17** | **2** (!) |
| U2 | 1 | light sensor | TI OPT3004DTSR | [C5220076](https://www.lcsc.com/product-detail/C5220076.html) | Extended* | 0.764 | 0.612 | 0.612 | 5 322 |
| BT1 | 1 | CR2032 holder | Keystone 3034 | [C5199422](https://www.lcsc.com/product-image/C5199422.html) | Extended* | 0.355 | 0.355 | 0.355 | 505 (snippet) |
| SW1 | 1 | button | Alps SKRPACE010 | [C139797](https://www.lcsc.com/product-detail/C139797.html) | Extended* | 0.067 (min 10) | 0.067 | 0.067 | 111 540 |
| C1, C2 | 2 | 22 µF 6.3 V X5R 0603 | Samsung CL10A226MQ8NRNC | [C59461](https://www.lcsc.com/product-detail/C59461.html) | Basic | 0.0221 | 0.0221 | 0.044 | 1.19 M |
| C3, C4 | 2 | 100 nF 16 V X7R 0402 | Samsung CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | Basic | 0.0021 | 0.0021 | 0.004 | 7.6 M |
| D1 | 1 | red LED 0603 | KENTO KT-0603R | [C2286](https://www.lcsc.com/product-detail/C2286.html) | Basic | 0.0077 | 0.0077 | 0.008 | 7.4 M |
| R1, R2 | 2 | 10 kΩ 1 % 0402 | UNI-ROYAL 0402WGF1002TCE | [C25744](https://www.lcsc.com/product-detail/C25744.html) | Basic | 0.0010 | 0.0010 | 0.002 | 8.9 M |
| R3 | 1 | 100 kΩ 1 % 0402 | UNI-ROYAL 0402WGF1003TCE | [C25741](https://www.lcsc.com/product-detail/C25741.html) | Basic | 0.0010 | 0.0010 | 0.001 | 6.7 M |
| R4 | 1 | 0 Ω 0402 | UNI-ROYAL 0402WGF0000TCE | [C17168](https://www.lcsc.com/product-detail/C17168.html) | Basic (not verified) | 0.0012 | 0.0012 | 0.001 | 1.2 M |
| R5 | 1 | 470 Ω 1 % 0402 | UNI-ROYAL 0402WGF4700TCE | [C25117](https://www.lcsc.com/product-detail/C25117.html) | Basic | 0.0009 | 0.0009 | 0.001 | 0.9 M |
| J1 | — | TC2030-NL SWD pads | — | — | not fitted | 0 | 0 | 0 | — |
| | **15 parts, 11 lines** | | | | | | | **$16.26** (@10), $16.79 (@5) | |

\* assumed. The module is **93 %** of the parts cost. All the passives together cost 6 cents.

**Notes:**
- U1 has only 2 in stock at LCSC. For 5 or 10 boards, JLCPCB must buy it through its "global
  sourcing" (from DigiKey/Mouser). That adds a sourcing fee and about a week. DigiKey showed about
  $10.71 at qty 1 (from a search summary, not verified), which could make it cheaper than LCSC.
- BT1: LCSC's data returned no product for C5199422 today, but the page still exists. The same part
  on a reel is **3034TR, [C5213768](https://lcsc.com/product-detail/Battery-Connectors_Keystone-3034TR_C5213768.html)**.
  I suggest changing the schematic's LCSC field to it (it hasn't been done). If neither is in stock,
  JLC's global sourcing can buy it from DigiKey (36-3034-ND, $0.68, it was on backorder).

## 2. Order cost: JLCPCB, PCB + Economic PCBA, rev C

The JLC fees are those in BOARD.md section 11
([price page](https://jlcpcb.com/help/article/pcb-assembly-price)).

**Solder joints:** 87 per board.
- U1 52, U2 8, the 9 passives and D1 20 (2 each), SW1 4, BT1 3.
- At $0.0017 each, that is $0.15 per board.

| item | 5 boards | 10 boards | source / status |
|---|---|---|---|
| parts (section 1) | 5 × 16.79 = **$83.94** | 10 × 16.26 = **$162.63** | LCSC prices |
| setup (Economic) | $8.18 | $8.18 | JLC price page |
| stencil | $1.53 | $1.53 | JLC price page |
| extended-part loading, 4 × $3.07 | $12.28 | $12.28 | JLC price page; classes assumed |
| solder joints, 87 × $0.0017 | $0.74 | $1.48 | JLC price page |
| PCB, 4 layers, 25 × 34.2 mm, 1.6 mm, HASL | ≈ $2 (JLC promo, "4-layer 50 × 50 mm, 5 pcs") | not found, estimated ≈ $5–10 | the promo is undated: **check the quote** |
| global sourcing for U1 | ? | ? | sourcing fee not published; it may be lower if U1 is bought at DigiKey's price |
| **subtotal before shipping** | **≈ $109** | **≈ $191–196** | |
| per board | ≈ $21.70 | ≈ $19.10–19.60 | |
| shipping to Europe | about $15–30 (estimate, not looked up) | same | JLC's calculator at checkout |
| EU import VAT | added at checkout or on delivery | | depends on country |

**A realistic total:** about **$125–140 for 5 boards**, or **$205–230 for 10**, delivered
before VAT. Most of that is the module.

### What it would have cost two-sided (rev A/B)

Standard PCBA fees for two sides:

| fee | amount |
|---|---|
| setup | $51.12 |
| stencil | $16.42 |
| fixtures | $16.42 |
| 11 feeder loadings × $1.53 | $16.83 |
| **total** | **$100.79** |

Rev C's fees are $21.99. Rev C saves **about $79 on every order**, and more again because it needs
no panel.

## 3. One-off, not per order: programming tools (PROGRAMMING.md)

- SWD probe: J-Link EDU Mini or Silicon Labs Simplicity Link Debugger.
- Cable: Tag-Connect TC2030-CTX-NL.

Their prices weren't checked here. You buy them once and they're not in the totals above.
