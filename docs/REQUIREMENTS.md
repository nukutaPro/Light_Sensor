# Light Sensor v3: requirements and proposed design (draft, waiting for approval)

Written 2026-12-09. This replaces the "re-place v2.2" plan in `PLACEMENT.md`, which is kept only for
reference. Nothing on the v3 board has been changed by any of this.

## Requirements (from you)

| # | requirement |
|---|---|
| R1 | Detect when the screen of the **Comelit 6721W** indoor monitor lights up. That happens when someone rings, even with the monitor muted, and lets you get a silent notification while the kids sleep |
| R2 | The sensor is fixed **directly onto the screen** (glue or tape) |
| R3 | Reports to your existing **Zigbee** bridge |
| R4 | **As small as possible**, about coin-cell size |
| R5 | At least **1 month** on one battery (longer is better) |
| R6 | Assembled by a service (JLCPCB or similar): 0402, QFN and LGA parts are fine |

Derived:

- **R7 Latency:** the notification should arrive within about 1–2 s of the screen lighting.
- **R8 Detection:** ignore room light changes. React to the screen, including a dark night image from the door camera.

## The decision that drives everything: battery and chip

A coin cell (CR2032) is 3.0 V nominal and sags under load and as it empties.

- **Espressif ESP32-H2 / ESP32-C6** (Zigbee-capable) need **3.0–3.6 V**, per the ESP32-H2-MINI-1
  datasheet. Run from a coin cell, they brown out. A boost converter would fix the voltage but drain
  the cell faster under ESP radio current. **Not suitable for a coin cell.**
- **Silicon Labs EFR32MG24** in the **MGM240S** SiP module runs from **1.8–3.8 V**, directly from the
  coin cell to its end of life. It is **7 × 7 × 1.18 mm** and has a deep-sleep current of about
  1.3 µA (EM2). This chip family is what commercial coin-cell Zigbee sensors use.

## Proposed design

| block | choice | why |
|---|---|---|
| Radio + MCU | **MGM240S** (EFR32MG24 SiP, built-in antenna, Zigbee 3.0) | Runs straight from the cell, tiny, sleeps at about 1.3 µA. It stays joined as a Zigbee *sleepy end device*, so a report goes out within tens of ms of a wake (R7) |
| Light sensor | **TI OPT3001** (or the newer **OPT3004**), USON 2 × 2 mm, 1.6–3.6 V | It has an **interrupt pin**: it watches the light by itself while the MCU sleeps, and wakes it only when the light crosses a threshold. This is what makes R5 easy. v2.2's VEML7700 has no interrupt pin |
| Battery | **CR2032** in an SMD holder on the back | About 220 mAh. My estimate of the average draw is roughly 5–10 µA: MCU asleep, sensor converting, an hourly Zigbee heartbeat, a few events a day. That works out to **over a year**, far above R5. To be confirmed on the real board with a current meter |
| Buffer | 2 × 22 µF ceramic on the cell | Covers the radio's few-mA bursts so the coin cell doesn't sag |
| UI | 1 small button (pair / reset), 1 LED on the back | Zigbee pairing. The LED faces away from the screen so the sensor can't see it |
| Programming | 6 SWD pogo pads (Tag-Connect style, no connector) | No connector height, no extra size |
| Removed | USB-C, LiPo charger, LDO, ESP32-C3, both v2.2 buttons, 11 test points | Not needed with a primary cell and Zigbee. The test points become a few pads on the SWD footprint and the rails |

**Board:** round, about **24–25 mm across** (a coin plus the holder's tabs), 4 layers kept as in v2.2,
or 2 layers if routing allows.

- **Screen side:** the OPT3001 in the middle, and nothing taller than it.
- **Back side:** CR2032 holder, module at the edge (its antenna must sit at the board edge, clear of
  the cell), button, LED.

That is about 20% of v2.2's board area.

## Firmware (affects your effort, not the board)

This part needs your decision. EFR32 Zigbee firmware is written in Silicon Labs' **Simplicity Studio**
(Zigbee/EmberZNet SDK, "sleepy end device" example), not Arduino or ESPHome. The device would
report standard Zigbee clusters, which ZHA understands directly and Zigbee2MQTT with a short
converter:

- **Illuminance Measurement** (lux);
- an **Occupancy or IAS-zone style "screen on" contact**, which drives the notification.

I can write this firmware after the hardware.

## Risks I want to remove before ordering

1. **How bright the 6721W screen is during a call, day and night.** The camera image at night may be
   dark. An LCD still leaks backlight on black, and with the sensor pressed on the glass that should
   be easy to see, but it needs measuring. **Cheap test with what you have:** tape your v2.2 board (its
   VEML7700) face-down on the screen corner, log lux over Wi-Fi, ring the bell by day and by night.
   That gives the threshold and the best spot on the screen (for example over a UI area that is always
   bright during a call).
2. **Radio range from a 25 mm board.** Small ground planes detune chip and SiP antennas. I will follow
   the MGM240S layout guide (edge placement, ground clearance). Range should be checked against where
   your nearest Zigbee router is.
3. **Attachment.** Use a removable clear tape or a thin foam ring that blocks room light around the
   sensor rather than glue on the screen, so the monitor isn't damaged.

## What happens to the original experiment

The goal stays the same: I place, pcb-router routes from zero, and we compare. The difference is that
the input is a **new schematic** that I draw, in a new KiCad project `light-sensor-v3/Light_Sensor_v3.*`.
The v2.2 copy in this folder stays only as the baseline.
