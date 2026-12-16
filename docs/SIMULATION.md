# Light Sensor v3: electrical simulation (ngspice)

What was simulated, how, and what it found. Simulator: **ngspice 42**, run in batch mode. Every
number below can be regenerated with two commands ([section 7](#7-how-to-re-run)).

> **Short version (rev C board, 2026-12-10; rev B gave the same results within 10 mV / 10 ns)**
> 1. **I2C and INT work as routed.** Rev B moved the pull-ups and run 7 connected them (BOARD.md
>    12.1). SCL rises in 102 ns and SDA in 92 ns at 400 kHz, against a 300 ns limit. Rev A, with the
>    open VBAT link, had a dead bus (kept in `sim/results_revA.json`). Rev C, single-sided: SCL 100 ns,
>    SDA 91 ns.
> 2. **A coin cell can't feed +10 dBm transmissions once it is half empty and cold.** VDD falls
>    below the 2.2 V the module's DC-DC needs, and near the end it collapses (brown-out). At 0 dBm,
>    VDD stays ≥ 2.44 V even then. **Approved: Zigbee TX power 0 dBm** (FIRMWARE.md F1).
> 3. **The LED is visible now.** Rev B's red KT-0603R with R5 = 470 Ω gets 2.1 mA at 3.0 V and
>    1.0 mA at 2.4 V. Rev A's green LED got 0.05–0.64 mA.
> 4. **Battery life is about 4 years**, set almost entirely by the sleep current (4.9 µA). A firmware
>    bug that leaves INT latched low cuts that to about 7 months (FIRMWARE.md F2).

## Contents

1. [Method: the whole board as a netlist](#1-method-the-whole-board-as-a-netlist)
2. [Part models and where each number comes from](#2-part-models-and-where-each-number-comes-from)
3. [Results](#3-results)
4. [What the results mean for the design](#4-what-the-results-mean-for-the-design)
5. [Limits: what this simulation does not cover](#5-limits-what-this-simulation-does-not-cover)
6. [Files](#6-files)
7. [How to re-run](#7-how-to-re-run)

## 1. Method: the whole board as a netlist

The simulation uses the **routed copper**, not the schematic. `sim/extract_copper.py` reads every
pad, track segment and via from `Light_Sensor_v3.kicad_pcb` with KiCad's pcbnew. Then
`sim/make_netlist.py` turns it into `sim/board.cir` (745 elements):

| board item | SPICE model | values for this stack-up |
|---|---|---|
| track segment, 0.2 mm | R + L in series, C/2 to GND at each end | 2.46 mΩ/mm, 0.40 nH/mm, 0.089 pF/mm (Z0 67 Ω) |
| track segment, 0.3 mm | same | 1.64 mΩ/mm, 0.34 nH/mm, 0.109 pF/mm (Z0 55 Ω) |
| via 0.4/0.2 mm | R + L, C to GND | 2.2 mΩ, 1.43 nH, 0.5 pF |
| GND pads, pours, planes | node 0 (ideal) | four GND layers joined by 38 vias |
| R1–R5, C1–C4 | real values; capacitors with ESR and ESL | section 2 |
| D1, SW1 | LED model, button as a resistor (open: 1 GΩ) | section 2 |
| U1, U2, BT1 | pin nodes (`U1_28`, `U2_8`, `BT1_1` …), driven by each testbench | section 2 |

How the values are computed:
- **Track resistance:** ρ_Cu = 1.72·10⁻⁸ Ω·m, 35 µm copper.
- **Track L and C:** microstrip over the plane 0.2104 mm below (εr 4.4, Hammerstad–Jensen with a thickness correction). L' = Z0·√εeff / c and C' = √εeff / (Z0·c).
- **Via inductance:** 0.2·h·(ln(4h/d) + 1) nH, with h and d in mm.

The extractor also checks connectivity electrically. On rev B **every net is in one piece**, the
same as KiCad DRC (0 unconnected). On rev A, VBAT was cut in two: the pull-up group R1/R2/R3 was
cut off. The rev A runs bridged it with a labelled 5 mm track (`results_revA.json`).

## 2. Part models and where each number comes from

All in `sim/models.lib`. **DS** = datasheet, **CALC** = computed, **ASSUMED** = typical value,
swept or flagged.

| part | model | source |
|---|---|---|
| **BT1** CR2032 | open-circuit voltage + internal resistance; 3 corners: fresh 25 °C (3.10 V, 10 Ω), half and cold (2.95 V, 30 Ω), near empty and cold (2.80 V, 50 Ω) | ASSUMED: typical published ranges. **The most uncertain number here: measure real cells** |
| **U1** MGM240S supply | constant-power load (its DC-DC): I = P(t)/V. P from the currents at 3.0 V: TX +10 dBm 23.4 mA, TX 0 dBm 4.6 mA, RX 802.15.4 5.8 mA, EM2 3.1 µA. MCU active 3 mA is ASSUMED | DS Tables 4.3, 4.4. Minimum VDD 2.2 V (DC-DC regulating), 1.8 V (bypass): DS Table 4.2 |
| U1 radio event | 1 ms wake → 0.3 ms CCA → 1.9 ms TX (data frame) → 0.9 ms ack → TX data-poll 0.6 ms → 3 ms RX → 1 ms MCU. "Worst": 3 MAC retries | ASSUMED from 802.15.4 frame timing at 250 kbit/s |
| U1, U2 I/O pins | open-drain = conductance to GND (U2 107 Ω from VOL ≤ 0.32 V at 3 mA; U1 50 Ω), 4 pF per pin; MCU internal pull-up 44 kΩ | U2: DS. U1 pull-up: DS (35–55 kΩ). Pin capacitance and U1 drive: ASSUMED (neither DS gives them) |
| **U2** OPT3004 supply | 1.8 µA (active, dark) | DS |
| **C1, C2** 22 µF 0603 X5R 6.3 V | C + 10 mΩ + 0.5 nH; swept: 1 pF (absent), **10 µF (effective at 3 V DC bias)**, 22 µF | 22 µF: DS. DC-bias loss ≈ 55 %: ASSUMED, typical for this case size |
| C3, C4 100 nF 0402 X7R 16 V | 90 nF + 30 mΩ + 0.4 nH | ASSUMED |
| **D1** KT-0603G | diode fitted to the DS typical I–V curve (n 6.0, Rs 7.5 Ω, 10 % rms error over 1–40 mA). Second model shifted to the highest Vf bin (3.1 V at 5 mA) | DS page 4 (bins), page 5 (curve). Below 1 mA the fit is extrapolated and probably **optimistic** |

## 3. Results

Raw numbers are in `sim/results.json`; testbenches and ngspice logs are in `sim/out/`.

### 3.1 Radio burst: VBAT at the module's VDD pin (`tb burst`)

![radio burst](sim/plots/1_radio_burst.png)

Lowest V(U1 pin 28), C1/C2 at their effective 10 µF (22 µF in brackets). Rev B; every value is
within 10 mV of rev A, since the supply path barely changed:

| event | fresh, 25 °C | half, cold | near empty, cold |
|---|---|---|---|
| report at +10 dBm | 2.85 V | **1.99 V** (2.28) | **collapses** (1.82) |
| 3 retries at +10 dBm | 2.85 V | **1.98 V** (2.20) | **collapses** (collapses) |
| report at 0 dBm | 3.04 V | 2.76 V | **2.45 V** |
| without C1/C2, report at +10 dBm | 2.85 V | 1.73 V | collapses |

"Collapses": a 70 mW load behind 50 Ω has no steady state at 2.8 V, so the voltage falls through
the brown-out level and the module resets.

### 3.2 Supply impedance (`tb pdn`)

![supply impedance](sim/plots/2_supply_impedance.png)

|Z| at U1 VDD with the cell's 10 Ω, C1/C2 at 10 µF effective:

| board | 1 kHz | 100 kHz | 1 MHz | 10 MHz | 100 MHz |
|---|---|---|---|---|---|
| **rev C** | 6.2 Ω | 0.08 Ω | 0.02 Ω | 0.25 Ω | 0.39 Ω |
| rev B | 6.2 Ω | 0.08 Ω | 0.03 Ω | 0.12 Ω | 1.5 Ω |
| rev A | 6.2 Ω | 0.08 Ω | 0.05 Ω | 0.55 Ω | 3.9 Ω |

Rev B is lower than rev A above 1 MHz because run 7 laid a shorter VBAT path between C3 and U1
pin 28. Rev C puts C3 1.5 mm from the pins, which takes 100 MHz down 4×. The resonance between C3
and the C1/C2 track moves, so 10 MHz is a little higher. Everything stays below 0.4 Ω from 100 kHz
up, which is far below anything the module would notice.

Without C1/C2 it is 6.6 Ω at 100 kHz, so they make the supply **80 × stiffer** in the range where
the module's DC-DC and the radio's bursts draw current. Above 10 MHz the track to C3 (5.7 mm)
dominates; the module's own internal decoupling, which is not modelled, covers that range. At U2,
C4 keeps |Z| below 0.75 Ω from 100 kHz up to 100 MHz.

### 3.3 I2C at 400 kHz (`tb i2c`)

![I2C](sim/plots/3_i2c_400k.png)

| board | SCL rise (30→70 %) | SDA rise | low level | verdict (fast mode: rise ≤ 300 ns) |
|---|---|---|---|---|
| **rev C, as routed** (R1/R2 10 kΩ) | **100 ns** | **91 ns** | 0.015 V / 0.031 V | passes, 3 × margin |
| rev B, as routed | 102 ns | 92 ns | 0.015 V (U1 drives) / 0.031 V (U2 drives) | passes, 3 × margin |
| rev B + MCU internal pull-ups also on | 83 ns | 75 ns | 0.018 / 0.038 V | passes, but costs current: keep them off (FIRMWARE.md F4) |
| rev A, as routed | never rises | never rises | — | bus dead (open VBAT link) |

Bus capacitance is about 10 pF (pins 8 pF + 1.7–1.8 pF of track), far below the 400 pF limit.

### 3.4 Interrupt line (`tb int`)

| board | current while INT is low | INT low level at U1 | rise after release |
|---|---|---|---|
| **rev C** (R3 100 kΩ) | **30 µA** | 3 mV | 1.0 µs |
| rev B (R3 100 kΩ) | 30 µA | 3 mV | 0.89 µs |
| rev B + MCU pull-up also on | 68 µA | 10 mV | 0.27 µs |

### 3.5 LED current (`tb led`)

![LED](sim/plots/5_led.png)

| LED | cell 3.0 V | 2.7 V | 2.4 V |
|---|---|---|---|
| **rev B: red KT-0603R, R5 470 Ω** | **2.1 mA** | **1.6 mA** | **1.0 mA** |
| rev A: KT-0603G typical curve, R5 1 kΩ | 0.64 mA | 0.42 mA | 0.23 mA |
| rev A: KT-0603G highest Vf bin, R5 1 kΩ | 0.34 mA | 0.16 mA | 0.05 mA |

The KT-0603G (green) was 10–100 × dimmer than its 5 mA datasheet point, and the model is
optimistic in that range (section 2). The red LED's model (Vf ≈ 1.9 V at 2 mA, generic red
AlGaInP) puts it at 2.1 mA on a fresh cell. A 50 ms blink then costs about 0.1 mC, about the same as
one radio report (FIRMWARE.md F5).

### 3.6 Battery life (`battery`, from the burst simulation)

One report (TX + data poll) takes **92 µC** from the cell (fresh, +10 dBm). Sleep: U1 EM2 with full
RAM 3.1 µA + OPT3004 converting 1.8 µA = **4.9 µA**. Usable capacity is assumed at 80 % of 220 mAh.

| use | average current | life |
|---|---|---|
| hourly heartbeat only | 4.93 µA | 49 months |
| + 20 rings a day | 4.95 µA | **49 months (4 years)** |
| + 20 rings, INT left latched low (firmware bug) | 34.9 µA | **7 months** |
| EM2 with 16 kB RAM retention (1.3 µA) | 3.15 µA | 77 months (the cell's shelf life limits first) |

The radio adds less than 1 % to the average: **sleep current is everything.** The requirement
(≥ 1 month) is met about 50 times over.

## 4. What the results mean for the design

| # | finding | action | needs |
|---|---|---|---|
| S1 | Pull-ups unpowered on the rev A board | **done (rev B):** pull-ups moved above U2, router run 7 (BOARD.md 12.1). I2C and INT verified on the routed copper (3.3, 3.4) | — |
| S2 | +10 dBm browns out a half-empty, cold cell (3.1) | **approved:** firmware TX power 0 dBm (FIRMWARE.md F1). Board unchanged | firmware |
| S3 | LED too dim (3.5) | **done (rev B):** D1 = KT-0603R red, R5 = 470 Ω | — |
| S4 | INT latched costs 30 µA (3.4, 3.6) | firmware: OPT3004 latch bit L = 0 (FIRMWARE.md F2) | firmware |
| S5 | Supply impedance (3.2) | none: C1/C2/C3/C4 do their job, and the layout adds no resonance below 10 MHz | — |
| S6 | I2C timing (3.3) | none: 3 × margin at 400 kHz | — |

## 5. Limits: what this simulation does not cover

- **RF.** The antenna, ANT_IN and RF_2G4IO are not simulated (SPICE is the wrong tool). They follow
  the Silicon Labs reference layout; verify range on the real board (BOARD.md 12.3).
- **The module's inside.** Its internal decoupling and DC-DC ripple are unknown and not modelled;
  only its supply current is.
- **The cell.** A real CR2032 recovers between pulses and its resistance depends on temperature,
  age and pulse length. The three corners bracket it, but **measuring a cell under a 25 mA, 2 ms
  pulse is the next step** before trusting 3.1.
- **The ground** is ideal (node 0): four GND layers joined by 36 vias, which is fine at these
  frequencies.
- Every node has a 1 TΩ shunt to ground (`.options rshunt=1e12`). It changes no result, but
  without it a net with no DC path in a testbench (nRESET, in rev B's I2C test) stops the solver.
- Pin capacitance and the MCU drive strength are assumed (4 pF, 50 Ω). Doubling the pin capacitance
  would raise the I2C rise times about 1.8 × (to about 170 ns), still within the 300 ns limit.
- Firmware timing (radio events) is modelled from 802.15.4 frame lengths, not measured.

## 6. Files

| file | what |
|---|---|
| `sim/extract_copper.py` | pads, segments, vias from the board (system python3, pcbnew) → `sim/copper.json` |
| `sim/make_netlist.py` | copper → `sim/board.cir` (as routed); `*_extract.json`: per-net length, R, C, connectivity. `sim/board_bridged.cir` is a copy of `board.cir` for rev B (it was rev A's board with the open link bridged) |
| `sim/results_revA.json`, `sim/results_revB.json` | rev A and rev B results, kept for comparison |
| `sim/models.lib` | part models (section 2) |
| `sim/run_sims.py` | testbenches, ngspice runs, plots, `sim/results.json` |
| `sim/out/` | generated testbenches (`*.cir`), ngspice logs, waveform data |
| `sim/plots/` | the plots above |

## 7. How to re-run

```sh
python3 sim/extract_copper.py Light_Sensor_v3.kicad_pcb sim/copper.json
python3 sim/make_netlist.py sim/copper.json sim/board.cir
cp sim/board.cir sim/board_bridged.cir                   # rev B: nothing to bridge
~/.venvs/v3-tools/bin/python sim/run_sims.py            # all, about 20 s
~/.venvs/v3-tools/bin/python sim/run_sims.py i2c led    # or some
```

When the board changes, re-run all of it: the extracted parasitics come from the copper.
