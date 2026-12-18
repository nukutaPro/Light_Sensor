# Rev C design goals

I designed this sensor to get a silent doorbell notification while the Comelit 6721W is muted. The sensor watches the display through the enclosure window, so the monitor needs no electrical modifications.

## What to test

| Goal | Test |
| --- | --- |
| Detect a call | Record illuminance with the display off and during a call. Repeat with a dark camera image at night. |
| Reject stray light | With the display off, switch the room lights and pulse D1. Neither should trigger a call notification. |
| Report over Zigbee | Pair with the intended coordinator. Confirm that the automation receives a screen-on event at the mounting location. |
| Notify within 1–2 seconds | Measure from the display lighting up to the notification arriving. Include the automation delay. |
| Run for at least one month on a CR2032 | Measure sleep current and capture radio bursts. Check battery life with a representative number of calls and periodic reports. |

These are prototype targets. [Simulation results](SIMULATION.md) cover electrical behavior. Optical performance and radio range still need testing on assembled hardware.

## Mounting and calibration

Try several positions with a removable mount before fixing the enclosure to the glass. Pick an area that lights up consistently during calls. Keep the antenna corner clear and use the light shield around the OPT3004.

Compare the highest screen-off reading with the lowest reading during a call. If the ranges overlap, adjust the position or shield and repeat the measurements before choosing a threshold. The sensor detects light, so other activity that wakes the monitor can also trigger a notification.

## Hardware and firmware

The [25 × 34.2 mm board](BOARD.md) carries the MGM240S, OPT3004 and cell holder on one side. The sensor can wake the sleeping module via its interrupt output. The [firmware](FIRMWARE.md) must configure the sensor and report events to the coordinator. A Zigbee illuminance report can also help with calibration.

The [earlier ESP32 design](COMPARISON.md) used USB and a rechargeable battery. Rev C has no charger.
