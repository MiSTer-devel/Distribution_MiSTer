# Osborne 1 for MiSTer

*[Leer en español](README_es.md) — the Spanish README has the full documentation
and development notes.*

An FPGA implementation of the **Osborne 1** (1981), the first commercially
successful portable computer, for the **MiSTer** platform. It runs the original
BIOS ROM 1.44 and boots CP/M 2.2 from single and double density disk images.

This repository started as a fork of
[jackpot51/Osborne_MiSTer](https://github.com/jackpot51/Osborne_MiSTer) by
Jeremy Soller, who started the project (CPU, ROMs and text video); his commits
are kept in the history. That core did not get past the start-up screen: there
was no disk controller, no PIAs, no interrupts and the memory banking was
incomplete. The machine has been rewritten
following the Osborne 1 Technical Manual and the MAME `osborne1` driver.

## Features

- Z80 at 3.9936 MHz (t80sv, the SystemVerilog T80) with clock enables from a 31.94 MHz system clock.
- 64 KB RAM, BIOS ROM 1.44 and the 7A3007-00 character generator.
- **Memory banking** as on the real board: ROM/RAM mode (I/O ports 0/1), BIT 9
  attribute RAM (ports 2/3) and the UB4A/UB6A flip-flops that force ROM mode on
  interrupt acknowledge and on the front panel RESET (NMI).
- **Interrupt mode 2** with the original vectors (IEEE PIA F0h, video PIA F8h,
  ACIA FCh).
- **Video**: 52 x 24 window over the 128 x 32 virtual screen, hardware
  horizontal and vertical scroll, half intensity, underline and block
  graphics. 15.6 kHz / 60 Hz, green, amber or white phosphor.
- **SCREEN-PAC** (OSD option): Osborne's 104 column board. The CP/M SETUP
  program detects it and offers 52, 80 or 104 physical columns. The video
  output keeps the same timing in both modes, so the scaler never loses sync.
- Two **MC6821 PIAs** (video/disk control and IEEE-488).
- **WD1793/MB8877 floppy controller**, two drives, read and write. Single
  density (100 KB) and double density (200 KB) images; the BIOS detects the
  density by itself, as on real hardware.
- **Serial port**: MC6850 ACIA with the board's baud rate clock (300/1200,
  600/2400, 1200/4800 or 2400/9600 jumper settings), interrupts and modem
  lines, connected to the MiSTer UART.
- Keyboard matrix from PS/2 and the beeper.
- Verilator testbench that boots CP/M with real disk images, scripted
  keyboard tests, a whole-library sweep and screenshot comparison on a MiSTer
  (`sim/README.md`).

Not implemented: IEEE-488 devices and the Nuevo Video 80 column board.

## Quick start

1. Copy `releases/Osborne_YYYYMMDD.rbf` to `_Computer/` on the SD card.
2. The ROMs are not included. Put them in `games/Osborne/` (the `osborne.zip`
   system files unpack there), or take them from the MAME `osborne1` set:

   | File | Contents | MAME name | CRC32 |
   |---|---|---|---|
   | `boot0.rom` | BIOS ROM 1.44, 4096 bytes | `3a10082-00rev-e.ud11` | `c0596b14` |
   | `boot1.rom` | character generator, 2048 bytes | `7a3007-00.ud15` | `6c1eab0d` |

   MiSTer loads both every time the core starts. Without them the screen stays blank.
3. Put raw disk images (`.IMG`/`.DSK`, 102400 or 204800 bytes) in
   `games/Osborne`. ImageDisk files can be converted with
   `python3 tools/imd2img.py disk.imd disk.img`.
4. Mount a CP/M system disk as Drive A: and press **Enter** at the prompt.

## OSD

| Page | Row | |
|---|---|---|
| top | Pri. drive A:, Drive B: | disk images (not remembered between core loads, like real floppies) |
| top | Load ROM | another 4 KB BIOS for this session (at the next core start `boot0.rom` is loaded again) |
| top | Apply and reset | resets with the OSD settings; "Changes pending" shows when SCREEN-PAC was changed and not applied yet |
| Machine | SCREEN-PAC (104 col) | the add-on board; waits for Apply and reset |
| Machine | Serial speed, Serial handshake | the board's jumpers (act at once) |
| Machine | RESET key (NMI) | the front panel RESET, the same as F10 |
| Video | Phosphor | green, amber, white |
| Video | Aspect ratio, Scale, Scandoubler Fx | the standard MiSTer rows. Original is the true shape, 1875:1408 (832 x 240 active at 15.9744 MHz, 0.1 % narrower than 4:3). On HDMI leave Scandoubler Fx at None for the largest integer scale (4x at 1080p) |

There is no *Swap Alt/Win keys* row: the Osborne keyboard has no keys that use Alt or Win.

**Keyboard**: keys follow the legends of a US PC keyboard; the Osborne's shifted
symbols are the same, so one layout serves. The PC `{ } ` ~` keys, which the
Osborne has no key for, send CTRL+`, . = /`, the way the Osborne ROM types them.
**F10** is the front panel RESET button. Backspace and Delete are cursor left.
Caps Lock is ALPHA LOCK, and the keyboard's Caps Lock LED shows it.

**Serial port**: choose the speed pair in the OSD (the Osborne jumpers; the
software selects low or high speed) and set the same speed in the MiSTer UART
menu. In CP/M, `STAT CON:=CRT:` moves the console to the serial port;
`RDR:=PTR:` and `PUN:=PTP:` are the serial reader and punch. That needs a
terminal on the other end (a USB serial adapter or the user port). With the
UART in *Modem* mode, MiSTer's modem only takes `AT` commands until a call is
up, so use a terminal program such as MDM740 (`OS1MDM7`) and dial with `ATD`.
See the Spanish README for details.

**SCREEN-PAC**: enable it in the OSD and boot a CP/M disk whose BIOS supports
it (for example the Osborne extended utilities disk). Run `SETUP`, choose
*C Screen size*, then the physical width, and save to memory or disk.

**Disk images and ROMs are not included.** The ROMs belong to their owners and
are not covered by the core's license.

## Chameleon96

The Chameleon96 version lives in
[shaeon/Osborne_MiSTer_ch96](https://github.com/shaeon/Osborne_MiSTer_ch96).
It follows this repository automatically: only the board wrapper and the MiSTer
framework differ, the machine is the same. Its RBF files are named
`Osborne_YYYYMMDD_ch96.rbf`.

## Building

Open `Osborne.qpf` in Quartus Prime Lite 17.0 and compile (or run `compile.sh`).

## Credits

- **Jeremy Soller (jackpot51)**: original Osborne_MiSTer project.
- **T80** Z80 core: Daniel Wallner, with fixes by Sorgelig and the MiSTer
  community; **t80sv**, its SystemVerilog translation by Rodimus
  (`rtl/t80sv/`).
- **wd1793**: Viacheslav Slavinsky and Sorgelig, adapted here for the Osborne
  disk formats.
- **MiSTer framework** (`sys/`): Sorgelig and the MiSTer-devel community.
- **Chameleon96**: MiSTer framework for the board by Manuel Teira (teiram),
  [Template_MiSTer_ch96](https://github.com/teiram/Template_MiSTer_ch96);
  first port by Maverick (Maverick-Shark).
- **MAME** `osborne1` driver (Wilbert Pol, Vas Crabb and the MAME team): main
  hardware reference.

## Thanks

To the **Retro-Wiki FPGA-dev Team**, especially **Ron, Manuel (teiram), Somhi,
Roderick, Rampa, Kyp and Benito**, for their help and patience.

## AI assistance and resources

Parts of this core were developed with the assistance of Claude (Anthropic),
used for code, simulation and documentation. Access to Claude was provided by
Advanced Computer Trading, S.L. (actsl.com), which also authorises the
publication of this work under the license below. All design decisions,
integration, testing on real hardware and final review were carried out by the
author, Shaeon (Carlos Palmero).

## License

Copyright (C) 2024 Jeremy Soller, (C) 2026 Shaeon (Carlos Palmero).

This program is free software: you can redistribute it and/or modify it under
the terms of the **GNU General Public License** as published by the Free
Software Foundation, either **version 3** of the License, or (at your option)
any later version. See [LICENSE](LICENSE).

The original repository shipped the GPL v2 text from the MiSTer template, but
several MiSTer framework modules it already included (`hps_io`, `sd_card`,
`scandoubler`, `ddr_svc`) are GPL v3 or later, so the combined work has to be
GPL v3. Third-party files keep their own copyright notices and licenses.

## Disclaimer

This project is provided **"as is", without warranty of any kind**, express or
implied. In no event shall the authors or contributors be liable for any claim,
damages or other liability arising from the use of this software, of the
hardware it runs on, or of any connected equipment. Use it at your own risk.

Osborne is a trademark of its respective owners. This project is not affiliated
with or endorsed by them.
