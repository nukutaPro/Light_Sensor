# Light Sensor v3: how to program it

**Short answer:** yes, you need two things that are not on the board:

1. a **SWD debug probe** that Silicon Labs' tools support, and
2. a **Tag-Connect TC2030-CTX-NL cable** that presses onto the board's 6 programming pads.

The board has no USB and no connector on purpose (REQUIREMENTS: no connector height, no extra
size). It has only 6 bare pads, J1. Everything else is free software.

## 1. What is on the board

J1 is a Tag-Connect **TC2030-NL** footprint: 6 gold pads plus 3 holes that locate the plug. It is on
the front (screen side), right of the antenna corner. Program the board **before** you stick it on
the screen.

| J1 pad | signal | module pin | what it does |
|---|---|---|---|
| 1 | VBAT | 28/30 (VDD) | tells the probe the board's voltage (VTref). It does **not** power the board |
| 2 | SWDIO | 17 (PA02) | debug data |
| 3 | nRESET | 47 | reset |
| 4 | SWCLK | 16 (PA01) | debug clock |
| 5 | GND | GND | ground |
| 6 | SWO | 18 (PA03) | debug trace output (optional, for logging) |

This is the standard Tag-Connect "Cortex" pin order, so the stock TC2030-CTX cables fit it without
an adapter.

## 2. What to buy

| item | why | notes |
|---|---|---|
| **SEGGER J-Link EDU Mini** (recommended for a personal project) | Simplicity Studio and Simplicity Commander drive J-Link probes directly. It has the 10-pin 1.27 mm Cortex debug connector the Tag-Connect cable plugs into | "EDU" licence: non-commercial use only. For commercial use, any other J-Link works the same way |
| **Tag-Connect TC2030-CTX-NL** | 6-pin "no-legs" plug-of-nails cable → 10-pin 1.27 mm Cortex connector | "NL" = no clips: hold it on the pads by hand for the few seconds a flash takes. The **TC2030-CLIP** (retaining clip) frees your hands for debugging sessions |
| a few CR2032 cells | the board powers itself from its cell while you program it | — |

Alternatives:

- **Silicon Labs Simplicity Link Debugger (SI-DBG1015A)**, Silicon Labs' own small J-Link
  ([product page](https://www.silabs.com/development-tools/wireless/simplicity-link-debugger)). It
  is cheaper than a full kit, but it ends in the 10-pin **Mini Simplicity** connector, not the Cortex
  connector. You would need a small adapter (or 6 wires) from its connector to the TC2030 cable or
  to the pads. Its pinout is in Silicon Labs' user guide UG548.
- **Any Silicon Labs development kit with a "debug out" connector** (for example a Wireless Pro
  Kit mainboard) can program an external board the same way. It also needs the Mini Simplicity
  adapter.
- **No Tag-Connect cable:** solder 6 thin wires to the pads for the first flash, or build a pogo-pin
  jig. It works, but is fiddly with 0.8 mm pads.

## 3. How to connect

1. **Insert a CR2032 into the board.** The board runs from its own cell; the probe only reads the
   voltage on pad 1.
   - **Never connect a supply to VBAT (pad 1) while a cell is inside.** A CR2032 is a primary
     lithium cell and must not be charged. If you want to use a bench supply instead (3.0 V on
     the holder's contacts), take the cell out first.
2. Plug the TC2030-CTX-NL into the J-Link (red wire = pin 1), and J-Link into the PC by USB.
3. Press the plug onto J1: the three pins go into the three holes, and only one orientation fits.

## 4. Software (free)

1. Install **Simplicity Studio 5** from Silicon Labs (Windows, macOS, Linux). It includes
   **Simplicity Commander**, the flashing tool, and the SDK with the Zigbee stack (EmberZNet).
2. With the board connected, Studio detects the probe. Choose the part: **MGM240SA22VNA2**
   (EFR32MG24 inside).
3. Two images go onto the module:
   - the **bootloader** (Gecko Bootloader), once. It is needed for over-the-air updates later, and
     the Zigbee examples expect it;
   - the **application**: start from Silicon Labs' Zigbee sleepy end device / sensor example and
     add the settings in [FIRMWARE.md](FIRMWARE.md):
     - TX power 0 dBm;
     - OPT3004 interrupt not latched;
     - EM2 sleep;
     - I2C on PA06/PA07 with the internal pull-ups off;
     - LED on PB00;
     - button on its pin with the internal pull-up on.
4. Flash from Studio (Run/Debug) or from the command line with Simplicity Commander. Commander can
   also erase the chip, read the module's EUI-64 and write the Zigbee install code. Its user guide
   (UG162) has the exact commands.
5. Once the bootloader is in, later application updates can go over the air through your Zigbee
   coordinator (Zigbee OTA). You then only need the cable again if a flash fails.

## 5. Order of work for a new board

1. Insert the cell and connect the probe. Commander should report the chip (MGM240S, EFR32MG24) and
   about 3 V on VTref. If it does not, check the cell and the plug's orientation.
2. Flash the bootloader, then the application.
3. Pair: press SW1 and watch D1 blink, while the coordinator is in join mode.
4. Only now stick it on the screen with the foam ring (BOARD.md 5, 12.5). In rev C the button and the
   LED face the screen.

## 6. With a Raspberry Pi Pico instead of a J-Link (your setup)

Added 2026-12-10. You have two Picos. One of them becomes a standard CMSIS-DAP debug probe with
Raspberry Pi's free **debugprobe** firmware. This replaces the J-Link and the Tag-Connect cable.

> **Not yet proven on this chip.**
> - Every piece is documented: debugprobe on a Pico, pyOCD with CMSIS-DAP probes, pyOCD flashing
>   through a vendor CMSIS pack, and Silicon Labs' EFR32MG24 pack.
> - I found no report of exactly this combination working on an MGM240S/EFR32MG24.
> - Fallbacks, in order: OpenOCD with the same Pico (its Series 2 support is patchy), then borrowing
>   a J-Link.

### 6.1 Make the probe

1. Download `debugprobe_on_pico.uf2` (Pico 2: `debugprobe_on_pico2.uf2`) from
   https://github.com/raspberrypi/debugprobe/releases.
2. Hold BOOTSEL, plug the Pico into USB, and copy the file onto the drive that appears. The Pico
   restarts as "Debugprobe (CMSIS-DAP)".

### 6.2 Wiring (cell OUT of the holder)

Solder 6 thin wires (30 AWG wire-wrap works) to J1's pads, or at least the 4 needed ones.

| Pico (probe) | J1 pad | signal |
|---|---|---|
| GP2 | 4 | SWCLK |
| GP3 | 2 | SWDIO |
| GND (e.g. pin 3) | 5 | GND |
| 3V3(OUT) (pin 36) | 1 | VBAT: **powers the board from the Pico**, so probe and target share one 3.3 V rail |
| — | 3 (nRESET) | leave open; pyOCD resets the chip over SWD |
| GP5 (UART RX), optional | 6 (SWO, PA03) | only if the firmware prints a log on PA03 |

**Never connect 3V3 to pad 1 with a cell in the holder.** The Pico would try to charge the CR2032,
which is a primary cell.

### 6.3 Software (on your Linux PC)

```bash
python3 -m venv ~/.venvs/pyocd && ~/.venvs/pyocd/bin/pip install pyocd
~/.venvs/pyocd/bin/pyocd pack update
~/.venvs/pyocd/bin/pyocd pack find mgm240      # if empty: pyocd pack find efr32mg24
~/.venvs/pyocd/bin/pyocd pack install <the part name it prints>
~/.venvs/pyocd/bin/pyocd list                   # the Pico probe must show up
~/.venvs/pyocd/bin/pyocd commander -t <part>    # first contact: it should read the chip; type "exit"
```

**Which target to use:** the module is MGM240SA22VNA2, with an EFR32MG24 inside (1536 kB flash,
256 kB RAM). If the pack has no MGM240S entry, use the EFR32MG24 part with the same flash and RAM.

### 6.4 Flash

Build both images in Simplicity Studio (free): the Gecko bootloader and the Zigbee application.
Studio writes `.hex` (and `.s37`) files. Then:

```bash
~/.venvs/pyocd/bin/pyocd erase -t <part> --chip
~/.venvs/pyocd/bin/pyocd flash -t <part> bootloader.hex
~/.venvs/pyocd/bin/pyocd flash -t <part> application.hex
```

Then disconnect the Pico, insert the cell and pair (section 5).

### 6.5 If pyOCD can't flash it

- **Try OpenOCD with the same Pico:**
  ```
  openocd -f interface/cmsis-dap.cfg -c "transport select swd" -f target/efm32s2.cfg -c "program application.hex verify reset exit"
  ```
  Mainline OpenOCD's Series 2 support is partial.
  [An out-of-tree driver](https://github.com/knieriem/openocd-efm32-series2) exists.
- **Otherwise borrow a J-Link** for one evening. Simplicity Commander then does it in one command.
