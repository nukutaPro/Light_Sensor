# Light Sensor v3: firmware requirements from the hardware

This repository provides the hardware design and configuration targets. Start with a Zigbee sleepy end device example and implement pairing, OPT3004 threshold handling and screen-on reporting. Configure the coordinator to turn that report into a notification.

The current and battery-life figures below are [model estimates](SIMULATION.md). Verify them on the assembled board before relying on them.

| # | setting | value | why | evidence |
|---|---|---|---|---|
| F1 | Zigbee TX power | **0 dBm** (not the +10 dBm maximum) | At +10 dBm the module draws 23.4 mA. A half-empty, cold CR2032 (≈ 30–60 Ω internal) then pulls VDD down to 1.99 V, below the 2.2 V the DC-DC needs. A nearly empty cell collapses completely. At 0 dBm (4.6 mA) VDD stays at 2.44 V or above in every corner. | SIMULATION.md 3.1, BOARD.md 12.10 |
| F2 | OPT3004 interrupt | **latch off**: configuration register 0x01, bit L (bit 4) = 0 | In latched mode INT stays low until the MCU reads the sensor. Each second it stays low costs 30 µA through R3. A missed read keeps it low indefinitely, which cuts battery life from about 4 years to 7 months. With L = 0, INT releases on its own when the light goes back inside the window. | SIMULATION.md 3.4 and 3.6 |
| F3 | Sleep mode | **EM2, keep only the RAM the stack needs** (16 kB retention if it fits) | Sleep current sets battery life: EM2 with full RAM is 3.1 µA, with 16 kB it is 1.3 µA. That is 49 against 77 months. | SIMULATION.md 3.6 |
| F4 | I2C pull-ups | **leave the MCU's internal pull-ups off** on PA06/PA07 | R1/R2 (10 kΩ) are on the board. The internal 35–55 kΩ would only add current while the lines are low. | SIMULATION.md 3.3 |
| F5 | LED (D1, red) | pulse ≤ 50 ms, events only | R5 = 470 Ω gives 2.1 mA at 3.0 V and 1.0 mA at 2.4 V. A 50 ms blink costs 0.1 mC, about one radio report. | SIMULATION.md 3.5 |
| F6 | Button (SW1) | internal pull-up on, debounce in firmware | no external pull-up on the board | schematic |

How to set F1 depends on the SDK. Use the stack's TX-power setting: in EmberZNet,
`emberSetRadioPower(0)` after the network comes up, or the network-steering TX-power option. Don't
set the power with RAIL directly, because the stack would override it.
