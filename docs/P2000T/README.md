# Philips P2000T for MiSTer

The Philips P2000T (1980): a Dutch Z80 home computer with a Mullard SAA5050
teletext display (40 x 24, 8 colours, mosaic graphics, double height,
flashing), a built-in mini-cassette drive (MDCR) and a cartridge slot that
holds BASIC. As far as we could find, no FPGA version of it existed before
this core.

Status: tested on MiSTer hardware: HDMI (all aspect and scale modes) and
15 kHz analogue output, Scandoubler Fx, BASIC, OSD, keyboard, cartridges,
joysticks, tape loading (normal and 6x turbo), saving to tape (CSAVE) and
the tape overlay; the serial port (Viditel terminal to Telstar), the
P2000M (80 columns), Philips disk drives (Disk BASIC) and the CP/M
co-board (Philips MCPM, F. Nater's CP/M with the RAM disk). All 484 tapes
of the p2000t/software and MAME collections reach their title, menu or
first prompt at 32 KB (80 KB for RDOS and Diag-Computrol), except programs
for hardware the core lacked when they were checked (JWS disk interface,
modem). Same behaviour in the Verilator simulator (`make -C verilator
test`).

## Installation

Copy `releases/P2000T_<date>.rbf` to `_Computer/` on the SD card and the
ROMs below to `games/P2000T/`. Tapes (`.cas`) and cartridges (`.bin`)
go anywhere under `games/P2000T/`; most P2000T software is collected at
https://github.com/p2000t/software. To save programs, put a copy of
`releases/Blank tape.cas` there too (see Saving to tape).

## Files

Put these in `games/P2000T/`:

| File | What | CRC32 |
|---|---|---|
| `boot0.rom` (or `boot.rom`) | monitor ROM, 4 KB (MAME `p2000.rom`) | 650784a3 |
| `boot1.rom` | the cartridge in slot 1: BASIC-NL 1.1, 16 KB (MAME `basic.rom`) | 9d9d38f9 |
| `boot2.rom` | P2000M only: the 80-column character ROM, 3 KB (ifilot p2000m-emulator `p2000m_charrom_upper.bin` + `p2000m_charrom_lower.bin`, joined in that order) | ba30c0ec |

`boot.rom` may also be the two joined (20 KB: `cat p2000.rom basic.rom >
boot.rom`). Without a cartridge the monitor waits for a tape.

## OSD

| Row | Page | Values | Notes |
|---|---|---|---|
| Tape | top | `.cas` | the MDCR (slot S0: recordings are written back to the file); every mount starts rewound |
| Drive 1, Drive 2 | top (Disk drives On) | `.dsk` | floppy images (raw sector dumps); written back as programs save |
| Cartridge | top | `.bin`/`.rom` | slot 1 (1000-4FFF); resets the machine |
| Load ROM | top | `.rom`/`.bin` | monitor (4 KB) or monitor + cartridge (20 KB); resets |
| Model | top | P2000T, P2000M | P2000M: 80 x 24 monochrome video board (needs `boot2.rom`) |
| Memory | top | 32 KB (default), 16 KB, 40 KB, 80 KB | 16 KB: RAM 6000-9FFF; 32 KB: + A000-DFFF; 40 KB: + E000-FFFF; 80 KB: E000 is six 8 KB banks (`OUT (94h),n`) |
| Disk drives | top | Off, On | the extension board's floppy controller and CTC; On forces 80 KB (the Memory row then reads "Memory: 80 KB") |
| CP/M co-board | top (Disk drives On) | Off, On | ifilot's P2000M CP/M co-board and the MultiWare RAM disk; see CP/M |
| Tape speed | P1 Machine | 6x, Normal | CPU and tape 6x while the motor runs (also when saving); taken at each motor start |
| Write protect tape | P1 Machine | Off, On | On: `CSAVE` stops with "Geen stopje", as with the tab broken out |
| Serial | P1 Machine | Direct, Viditel 1200/75 | see Serial port |
| Write protect disks | P1 Machine (Disk drives On) | Off, On | |
| UART mode | MiSTer menu | | the serial port's connection (Modem for the internet); speeds 1200, 9600, 4800, 2400, 300 |
| Rewind tape | P1 Machine | button | |
| Eject tape | P1 Machine | button | empties the deck until the next mount, so a reset gives plain BASIC |
| Aspect ratio, Scale, Scandoubler Fx | P2 Video | standard | |
| P2000M monitor | P2 Video | Green, Amber, White | phosphor colour |
| Tape overlay | P2 Video | On, Off | status bar while the deck moves, `TYPE CLOAD ↵` while a fresh tape waits |
| Keyboard | P3 Input | PC (US), Positional | see below |
| Joysticks | P3 Input | 1 Arrows 2 Keypad, 1 Keypad 2 Arrows | see below |
| Tape audio | P4 Audio | Off, On | the tape's read clock while the deck moves |

Model, Memory, Disk drives and CP/M co-board wait for **Apply and reset**; the others act at once.

Settings last until the core is unloaded. To keep them (for example Disk
drives and CP/M co-board On), choose **Save settings** on the MiSTer system
page (Right from the main OSD page); they go to `config/P2000T.CFG` and come
back at the next core load.

## Loading a tape

Mount the `.cas` and type `CLOAD` ↵ in BASIC; the program starts by itself.
BASIC also loads the first program on the tape by itself at power-on, so
mounting a tape and pressing Apply and reset works too. It also means a
reset with a tape in the deck loads the game again: use Eject tape first to
get back to the BASIC prompt. Memory starts at 32 KB; at 16 KB (the basic
P2000T) many programs stop with "Out of memory" or keep reloading the tape.

`.cas` is the M2000 / MAME format: 1280 bytes per tape block (a 256-byte area
with the 32-byte block header at 30h, then 1024 data bytes). The core rebuilds
the real tape from it (gaps, marks, phase-encoded bits at 168 µs, checksums)
and the monitor ROM reads it with its own routines, as on the real machine.
Up to 64 KB (51 blocks; the largest tape in the p2000t/software collection
is 43).

## Saving to tape

`CSAVE "name"` ↵ records on the mounted tape, at either tape speed, and the
changed blocks are written back to the `.cas` file when the motor stops.
MiSTer can't make a mounted file longer, so the file's size is the
cassette's length: to start a new tape, **copy** `releases/Blank tape.cas`
(42 empty blocks, one side of a real cassette) to `games/P2000T/` under a
new name and mount the copy. `CSAVE` appends after the last program, like
the real recorder; with no room left it stops with "Cassette fout E" (the
`.cas` files from the collections are full: nothing can be added to them).
**Write protect tape** On keeps any tape as it is.

In the image a blank block is all zeros: the recording is the blocks before
the first blank one.

## Joysticks

As the period MW9 joystick module and ifilot's joystick cartridge, a
joystick presses keys, so every game played with these keys works with it:

| | stick 1 | stick 2 |
|---|---|---|
| up, down, left, right | arrow keys | keypad 8, 2, 4, 6 |
| fire | Space | keypad 0 |

**Joysticks** swaps the two.

## Serial port and Viditel

The P2000T's 25-pin printer / V24 port is connected to the MiSTer UART. The
CPU drives it bit by bit, so its speed is the program's: `LPRINT` / `LLIST`
send at 1200 baud 8N1, pc2p2000t at 9600. Set the same speed in the MiSTer
menu's **UART mode**. With no UART mode the port reads "not ready", as with
nothing plugged in.

### Viditel / viewdata

Viditel, the Dutch PTT videotex service (1980-1997), sent 40 x 24 teletext
pages over a 1200/75 baud modem; the P2000T was a popular terminal for it.
The tape collection has the terminal programs, in `cassettes/Telecom/`:
**Viditel terminal 3.2**, Viditel terminal, Viewdata terminal (v2.2), M2009
Viewdata terminal and Term.M2009 V4.8P. Viditel itself is gone, but several
viewdata bulletin boards run on the internet today, and MiSTer's soft modem
(MidiLink) dials them over telnet.

The terminals send at 75 baud and receive at 1200, 7 data bits + even
parity, and drop received characters with the wrong parity; MiSTer's UART
and today's services use one speed and 8N1. **Serial: Viditel 1200/75**
converts both ways: the P2000's 75-baud characters go out at the UART speed
without parity, and incoming 8N1 characters reach the P2000 at 1200 with
even parity (buffered, so a faster UART works too).

1. MiSTer menu (F12, then the core's menu header / Esc for the MiSTer
   menu): **UART mode** = **Modem** (MidiLink, TCP) at 1200 (or faster).
   MidiLink's own speed must be the same: add to
   `/media/fat/linux/MidiLink.INI`

       [P2000T]
       TCP_BAUD = 1200

   or type `ATBAUD1200` in the terminal before dialing.
2. Core OSD: **Machine > Serial = Viditel 1200/75**.
3. Load **Viditel terminal 3.2** (Tape, then `CLOAD`). It sends what you
   type to the modem and shows what comes back, so the modem echoes the
   command: type `ATDTglasstty.com:6502` ↵ (`*` also works in place of
   `:`). Telstar's welcome page appears; `#` (Shift+3) continues, page
   numbers are `*` number `#`, as on Viditel. `+++` then `ATH` hangs up.

Tested on a MiSTer (December 2026): Viditel terminal 3.2 dialed Telstar
through MidiLink and showed its welcome page and Main Index with colours,
double height and mosaics (`docs/hw_20261202/telstar_*.png`). Telstar's
page 6 (Gateway services) leads on to NXtel, Teefax and CCl4.

Viewdata bulletin boards on the internet (from client lists and the
services' own pages, 2025; we have not dialed all of them, and services come
and go):

| Board | Address | Notes |
|---|---|---|
| Telstar | `glasstty.com:6502` | the best known; 8N1 (raw TCP: `ATTEL0` if pages come out garbled) |
| Telstar | `glasstty.com:6503` | second Telstar server, 8N1 |
| NXtel | `nx.nxtel.org:23280` | ZX Spectrum Next viewdata BBS |
| Tetrachloromethane (CCl4) | `fish.ccl4.org:23` | |

Sources: [Telstar](https://glasstty.com/telstar),
[NXtel client list](https://github.com/Threetwosevensixseven/NXtel/blob/master/sd/NXtelX.cfg),
[MidiLink](https://github.com/MiSTer-devel/MidiLink_MiSTer) (AT commands,
`MidiLink.INI`), [MiSTer wiki: internet from supported cores](https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Internet-and-console-connection-from-supported-cores).
The content is English (Prestel-style); no Dutch Viditel archive is online
as a live service.

### Other serial software

- **pc2p2000t** (p2000t/software `utilities/pc2p2000t`): load `.cas` files
  from a PC at 9600 baud 8N1 (UART mode with a USB-serial cable or MiSTer's
  serial console setup).
- **RS232 load & save**, **Telex ontvanger**, **RTTY** and the telesoftware
  programs in `cassettes/Telecom/` use the same port.

## P2000M

**Model = P2000M** is the office model: the same CPU board, monitor ROM and
keyboard, with a separate video board for an 80 x 24 monochrome monitor
(8 x 12 dots per character, 12 MHz, 50 Hz) instead of the SAA5050 teletext
chip. Each character has 4 attribute bits in a second RAM at 5800-5FFF
(graphic, underline, blink, inverse); bit 7 of a character is the cursor,
a blinking underline. The monitor ROM finds the attribute RAM by itself and
centres its start-up text for 80 columns. Put the character ROM in
`games/P2000T/boot2.rom` (see Files).

BASIC and the cartridges run (80-column programs such as screentest and
the Philips maintenance cartridge use the full width); teletext programs
show their control codes as blanks and their mosaics as letters, as on a
real P2000M. Its main software, CP/M and Philips Disk BASIC, needs **Disk
drives** (below). The tape drive is kept (MAME does the same; whether every
P2000M had one is disputed).

## Disk drives

**Disk drives = On** fits the Philips extension board: a µPD765 floppy
controller (ports 8C-8F, control at 90h), a Z80 CTC (88-8B) that takes over
the interrupts (the monitor then runs in IM 2), and the 80 KB memory it
needs (bank 1 at E000 holds the DOS). Two drives, **Drive 1** and **Drive 2**
in the OSD, take raw `.dsk` images: 16 sectors of 256 bytes per track, the
geometry from the size (143 360 bytes = 35 tracks single sided, 163 840 =
40 SS, 286 720 = 35 double sided, 327 680 = 40 DS, 655 360 = 80 DS). What a
program writes goes back into the image file.

There is no disk ROM: at power-on the monitor itself loads two tracks from
drive 1 when the cartridge asks for a DOS (BASIC-NL 1.1 and the disk BASIC
cartridges do). With no disk in the drive the board reports "not ready" and
the machine starts normally.

| Disk | Cartridge | How |
|---|---|---|
| Philips Disk BASIC 1.6 UK (`diskbasic_1.6uk.dsk`, 35 SS) | `Basic-24.bin` (P2306 24K Disk BASIC) | starts by itself: answer the two questions (↵); `SYSTEM B` for drive 2, then `FILES`, `LOAD"name"`, `SAVE"name"` |
| VOLORG (`volorg.dsk`, data disk) | Disk BASIC in drive 1 | `SYSTEM B` ↵, `RUN"VOLORG"` ↵: the P2000 Disk Utility |
| JWSDOS 5.0 (`jws-sytem.dsk`, 40 DS) | BASIC-NL 1.1 | `DEFUSR=5:?USR(0)` ↵: JWS DISK SYSTEM and the Utilities II menu (format, copy, Tetris, ...) |

The disk images are in p2000t/software (`disks/`). To save, put a **copy**
of `releases/Blank disk.dsk` (35 tracks, single sided, all zero) in drive 2:
Disk BASIC's `SYSTEM B`, `SAVE"name"`, `FILES`, `LOAD"name"` work on it as
it is. `FILES` on the Disk BASIC system disk itself gives "Disk I/O error":
that disk has no directory (and `SAVE` refuses `volorg.dsk`, whose first
entry starts like a system disk).

## CP/M

**CP/M co-board = On** (with Disk drives On) adds Ivo Filot's CP/M
co-board for the P2000M ([p2000m-cpm-coboard](https://github.com/ifilot/p2000m-cpm-coboard),
CPLD revision 0.7) and the MultiWare RAM disk. Writing a value with bit 7
set to port 20h switches the CPU to the CP/M memory map: the machine's RAM
from 0000, 16 KB of the board's own RAM at A000-DFFF, the cartridge's
second 4 KB at E000 and the video RAM at F000. Bit 0 together with A13-A11
opens one of seven more 16 KB banks at 4000-7FFF (`LD A,81h|(n<<3)`,
`OUT (20h),A`). The RAM disk (256 KB, ports 95-97) lives in the MiSTer's
DDR3.

Set Model = P2000M, Disk drives = On, CP/M co-board = On, Apply and reset,
then mount the pair below (Save settings keeps the three for next time). The cartridges and disks come from
[ifilot/p2000m-emulator](https://github.com/ifilot/p2000m-emulator)
(`assets/software/`); rename the disk `.bin` files to `.dsk`.

| CP/M | Cartridge | Drive 1 | How |
|---|---|---|---|
| Philips MCPM 2.2 (56K, BIOS 3.1) | `mcpm.bin` | `mcpm_system.bin` | `BOOT:` ↵, then `A>`: `DIR`, `STAT`, `PIP`, `ED`, `DDT`, `ASM`; A: is the floppy |
| NBIOS / P2DOS / ZCPR2 (F. Nater, Seeters) | `cpm_nater.bin` | `cpm_seeters_system.bin` | boots to `A>`; A: is the RAM disk, B: the floppy |

The RAM disk is cleared (formatted empty) when the core loads or the
co-board is switched on; a reset keeps it, as on the real card. Nater's
NBIOS maps the floppy differently from MCPM, so programs on the Seeters
disk (B:) do not load ("Bad sector"); ifilot's emulator notes the same.

## Keyboard

- **PC (US)**: keys type what is printed on a US keyboard; symbols the P2000
  keeps elsewhere are sent with the right P2000 Shift (`"` = Shift+2, `=` =
  Shift+0, `+` = Shift+;, `*` = Shift+:, `^` = Shift+@). `_ { } | ~ \` have no
  P2000 key. `[` = the ¼ ¾ key, `]` = the →← key, `` ` `` = the < > key.
- **Positional**: by position, as MAME maps it.
- Both: Esc = CODE, End = CLRLN, the numeric keypad (keypad Enter = keypad
  `,`, keypad `.` = `00`).
- Cassette function keys (both layouts). On the P2000 they are Shift +
  keypad; they also work that way here:

  | PC key | P2000 key | also |
  |---|---|---|
  | F1 | ZOEK (search) | Shift + keypad 1 |
  | F2 | START | Shift + keypad 3 |
  | F3 | STOP | Shift + keypad Enter |

  Games use them: Ghosthunt starts with START, STOP pauses it.
- Caps Lock: in the PC layout it works like a PC Caps Lock (each press
  toggles, letters only, the keyboard's Caps LED shows it). In the
  Positional layout it is the P2000 SHIFT LOCK: it shifts every key and only
  Shift releases it, as on the real machine.

The monitor reads the Shift row after the key rows, so a key that arrives
together with its Shift would type twice. The core queues key events and
applies them in order: a key goes down 40 ms after the Shift it needs is
stable, stays down at least 40 ms and is followed by 30 ms with no key, so
fast typing (or pasting through a KVM) is neither doubled nor lost.

## Video

PAL, 50 Hz non-interlaced (the real P2000T only uses odd fields), 313 lines,
text at character times 15-54 and lines 49-288 (Field Support Manual
p3-11/3-12). The picture is 480 x 240 at 12 MHz (SAA5050 half-dots, for
character rounding). Original aspect 59:48 (480 × 7.375/12 = 295 square
pixels : 240). On HDMI, leave Scandoubler Fx at None for the largest integer
scale. A byte with bit 7 set is shown inverted (the cursor). Port 30h is the
scroll register (first column, bit 7 blanks the display).

## How it is built

| Part | File | Source of truth |
|---|---|---|
| Z80 | `rtl/t80sv/` | ColecoAdam_MiSTer's t80sv (SVI-328 CPU test bench fixes) |
| machine, memory map, I/O | `rtl/p2000t.sv` | Field Support Manual, T&M Reference Manual, MAME `p2000t.cpp` |
| SAA5050 | `rtl/saa5050.sv` | new; behaviour from MAME `saa5050.cpp`; font = MAME's verified dump (CRC 201490f3) |
| display timing | `rtl/p2000_video.sv` | Field Support Manual (SAA5020 timing chain) |
| MDCR | `rtl/p2000_mdcr.sv` | MAME `p2000t_cas.cpp` / `mdcr.cpp`, monitor `Cassette.asm` |
| keyboard | `rtl/p2000_keyboard.sv` | MAME KEY.0-9 |
| tape overlay | `rtl/p2000_tape_overlay.sv` | VG5000 / SVI-328 cores |
| P2000M video | `rtl/p2000m_video.sv` | Field Support Manual §3.2, ifilot p2000m video measurements (`docs/p2000m-spec.md`) |
| floppy controller, CTC | `rtl/p2000_fdc.sv`, `rtl/p2000_ctc.sv` | Field Support Manual §3.3, M2200 manual, monitor / JWSDOS / PDOS disassemblies (`docs/disk-spec.md`) |
| CP/M co-board, RAM disk | `rtl/p2000t.sv`, `rtl/p2000_ramdisk.sv` | ifilot p2000m-emulator (`docs/bank-switching.md`, `technical-notes.md`, `p2000_machine.cpp`) |

The 20 ms interrupt: the SAA5020's DEW window sets a latch while port 10h
bit 6 (KBIEN) is 1; writing KBIEN = 0 clears it (the monitor's keyscan at
0038h does 00 then 40h). IM 1. Without the disk board there is no CTC, so the monitor's `initkey`
test stays in IM 1; with it the tick clocks CTC channel 3 and the monitor
uses IM 2.

Not modelled: the black glitches the real video shows when the CPU and the
display fetch collide (and the P2000M's video wait states); ifilot's
SD-card cartridge; a printer (LPRINT goes to the serial port).

## Simulator

`verilator/`: `make`, then for example

```sh
./obj_dir/Vp2000t_sim --rom ../software/roms/p2000.rom --cart ../software/roms/basic.rom \
   --mem 32 --turbo --tape game.cas --frames 600 --png out/game.png --text-end
./obj_dir/Vp2000t_sim ... --type 'PRINT 12*3\n@200'      # into the matrix
./obj_dir/Vp2000t_sim ... --paste 'print "a=";7+8\n@220'  # through the PS/2 keyboard module
```

`--help` lists everything (Z80 trace in MAME tracelog format, VCD, I/O log,
beeper WAV, memory peeks). `make test` runs the regression
(`tests/run_tests.sh`); `tools/sweep.sh` boots a list of tapes and keeps the
last screen of each.

## Build

Quartus 17.0 Lite: `quartus_sh --flow compile P2000T`. `sys/` is
Template_MiSTer d6324f2 (2026-11-20), unmodified.

## Credits

- MAME p2000t driver (Paul Daniels), MDCR device (Erwin Jansen), cassette
  format (Curt Coder), SAA5050 device (Curt Coder): the behavioural reference.
- p2000t/documentation (scans of the Philips manuals, the commented monitor
  disassembly), p2000t/software, p2000t/M2000 (Marcel de Kogel's M2000).
- Ivo Filot's P2000T hardware projects and MMulator's documentation.
- t80sv: T80 (Daniel Wallner and others), SystemVerilog port from the SVI-328
  / ColecoAdam cores.
