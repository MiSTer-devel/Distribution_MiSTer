# Exelvision EXL 100 / Exeltel for MiSTer

*[Leer en español](README_es.md)*

MiSTer core for the French **Exelvision EXL 100** (1984) and its Videotex
sibling, the **Exeltel** (sold in Spain as the **Amper Exeltel-VX**). It is the
same machine that runs on the Poseidon, SiDi, Calypso and MiST
([shaeon/exl100](https://github.com/shaeon/exl100)), wrapped in the MiSTer
framework: both TMS7000 processors with their original ROMs, the TMS3556,
TMS5220 speech, Exelbasic, cartridges, `.K7` tapes with turbo loading, the
EXL135 disk unit and the Exelmémoire.

Author: Shaeon (Carlos Palmero). MiSTer fixes and tape features: alanswx.

## Installation

- Copy the `.rbf` from `releases/` to `/media/fat/_Computer/`.
- The core needs the system ROMs in `/media/fat/games/EXL100/`. They are not
  part of this repository:
  - `boot.rom`: every ROM of both machines, the EXL135, the Exelmémoire and
    the speech ROM (144896 bytes, CRC32 `b01be681`). It is the other boards'
    `EXL100.ROM`, renamed; how it is put together is described in
    [shaeon/exl100 `sd/`](https://github.com/shaeon/exl100/tree/main/sd). It
    loads by itself when the core starts.
  - `boot2.vhd`: the Exelmémoire (16K, blank), in this repository's `SD/`
    folder. MiSTer mounts it in drive 2 at start-up and the core saves the
    Exelmémoire contents to it. Copy it again to clear it. It can also be
    mounted by hand (*Peripherals > Exelmemoire file*).
- Cartridges (`.rom`/`.bin`), tapes (`.k7`) and disks (`.fd`) can go in the
  same folder.

## Using it

- **Exelbasic** is a cartridge: load `ExelBASIC` (or `ExelBASIC+`) with *Load
  cartridge*. A few tapes (Civil War, Startrek) need ExelBASIC+.
- **Tapes**: load a `.K7` with *Load tape*. A hint at the bottom of the screen
  shows what to type, read from the tape's own header, e.g.
  `TYPE LOAD"1.KART"↵ ESC`. With *Tape start: Auto* the tape starts by itself
  when `LOAD` reads it; ESC starts the read. While it loads, a status bar shows
  the position, the length and the speed; when the program is in, the hint
  says `TYPE RUN↵`. Binary images and data files get no hint.
- **Keyboard**: the EXL 100 has no backspace. Its delete key removes the
  character *under* the cursor. PC **Backspace** sends ← then delete; PC
  **Delete** is the EXL delete. Modifiers are sent before the key, as the real
  infrared keyboard does.
- **Disks**: mount an `.fd` in Disk A: and the core boots from it (ExelDOS).
- **Exelmémoire**: turn it on in *Peripherals* (the machine resets). The first
  time, format it: `CALL CROS`, then `FMT` and a name. After that
  `SAVE "2.NAME"` / `LOAD "2.NAME"` use it as a RAM disk, kept in `boot2.vhd`
  across power cycles.

## OSD

| Option | |
|---|---|
| Load cartridge | EXL 100 cartridge: 8K, 16K or 32K images (TOSEC/MAME), or 32256-byte images that start at 0200 |
| Disk A: / Disk B: | EXL135 `.fd` images |
| Load tape | `.K7` tape |
| Tape play/pause, Tape stop & rewind | Manual tape control |
| Tape speed | *5x* (default) or *Normal*. Only the tape routine of the ROM runs fast; programs always run at normal speed, and `SAVE` is never sped up |
| Tape start | *Auto* (default): the tape plays while the ROM reads it and pauses after. *Manual*: use Tape play/pause |
| Machine | EXL 100 or Exeltel/Amper (changing it resets) |
| **Video & audio** | |
| Aspect ratio, Scandoubler Fx, Scale | The usual MiSTer ones |
| Speech (TMS5220) | *On* (default). All EXL 100 sound and music comes from the speech chip |
| Tape sound | *Off* (default) or hear the tape while it loads |
| Tape overlay | The tape hint and status bar, *On* (default) or *Off* |
| **Peripherals** | |
| Disk unit (EXL135) | *Auto*: connected when a disk is mounted, and boots from it |
| Exelmemoire 16K, Exelmemoire file | Battery-backed RAM cartridge, saved to the SD card |
| Exelmouse | The PS/2 mouse as an Exelmouse |
| Exeltel cartridge slot | The Exeltel's cartridge slot |
| Exeltel modem link | Speed of the modem's serial link |
| Modem carrier | *When off-hook*: carrier as soon as the software goes off-hook; *Always*: always |
| **Input** | |
| Keyboard | *US (PC)* (default) or *Spanish (PC)*: what is printed on the PC keyboard; *Original EXL*: AZERTY by position |
| Joystick | First pad on the keyboard receiver (orange) or the white one |
| **ROMs** | Reload EXL100.ROM or load single ROMs |

## Known issues

- The machine runs about 3.5% slower than a real EXL 100 (measured on the
  Virus title music against a real-hardware recording; the pitch is exact).
- Typing faster than about 8 keys per second drops keys (the infrared keyboard
  link is slow and the key queue holds 8).
- About a dozen TOSEC tapes do not load at normal speed either (some are bad
  dumps).

## What changes from the other boards

The machine is in `rtl/exl100` (from [shaeon/exl100](https://github.com/shaeon/exl100),
with the fixes below). The MiSTer part lives in `EXL100.sv`, which does what
`exl100_top.sv` does on the MiST boards:

- **Clock**: a 50 to 29 MHz PLL (4 × 7.25 MHz, the TMS3556 dot clock). It is
  also `CLK_VIDEO`; one dot every 4 cycles.
- **Memory**: everything in block RAM, as on the Poseidon. **No SDRAM module
  is needed.**
- **Video**: the TMS3556's 8 colours through MiSTer's `video_mixer`
  (scandoubler, HQ2x, scanlines, HDMI scaler), with the tape overlay on top.
- **Keyboard and mouse**: `hps_io`'s `ps2_key` and `ps2_mouse`, converted to
  the `user_io` interface that `exl_ps2` and `exl_raton` expect.
- **Exelmémoire**: on MiST the firmware mounts `EXL100.HD2` by itself; here
  `boot2.vhd` does it.
- **Exeltel modem**: the serial link goes through MiSTer's UART (*UART* menu
  in the OSD) instead of the `PUERTO_MODEM` pins. The serial printer is not
  connected.

Changes to the machine for this release:

- **TMS5220**: the stop flag of one utterance survived into the next, so a new
  key click could stall the speech chip with READY inactive forever and the
  7041 stopped reading the keyboard (keys repeating, keyboard locked).
- **Keyboard**: US layout, a key queue so fast typing and OSD paste work, keys
  released by their PS/2 code, Backspace/Delete.
- **Tapes**: 5x turbo (CPU, tape and infrared timing together, only inside
  the ROM tape routine), automatic start/stop, `SAVE` detection, tape time.
- **Cartridges**: TOSEC/MAME 8K/16K/32K images mapped like MAME.
- **TMS3556**: reading VRAM through 0124 advances the pointer, and 0128 only
  marks the next read as the first one, as in MAME. Programs that read the
  screen memory back in a loop (Musical A, from Les Editions Parallèles) hung.

## Building

With Quartus 17.0 (`EXL100.qpf`) or `build.bat`.

`rtl/exl100/test` has the Verilator system simulation (`make sistema`,
`exlrun.py` for one title, `sweep.py` for a whole collection) and the unit
testbenches. They preload the ROMs from `rtl/exl100/roms/*.hex`, which are not
included here: generate them from your own dumps as described in
[shaeon/exl100](https://github.com/shaeon/exl100).

## Credits

Those of the core ([shaeon/exl100](https://github.com/shaeon/exl100#credits)):
TMS5220 by d18c7db, fdc1772 by Till Harbaum and gyurco, the **MAME** `exelv`
driver, DCexel and DCexeltel by Daniel Coulom, ti99.com, TOSEC and Gregory
(Torlus). The MiSTer framework (`sys/`, MiSTer-devel, Sorgelig). The tape
overlay font and layout follow the VG5000 MiSTer core.

To the **Retro-Wiki FPGA-dev Team**, especially Ron, Manuel (teiram), Somhi,
Roderick, Rampa, Kyp and Benito.

## License

GPL v3, like the core (the `sys/` framework is GPL v2 or later). The ROMs
belong to their owners and are not covered by this license, and are not
distributed here.

---

Developed with the help of Claude (Anthropic).
