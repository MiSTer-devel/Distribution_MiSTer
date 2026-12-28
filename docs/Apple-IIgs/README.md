# Apple IIGS for MiSTer

This repository contains a Verilog recreation of the Apple IIGS computer for the MiSTer FPGA platform. It is based on the SNES VHDL 65C816 core and has been heavily optimized for hardware simulation accuracy, compatibility, and cycle-exact timing by studying Clemens, KEGS, MAME, and real Apple IIGS hardware.

## Core Features

- **65C816 CPU & Turbo Acceleration**:
  - Emulates the 65C816 microprocessor at a cycle-exact stock speed of 2.86 MHz (includes correct RAM refresh cycle delays of ~8% in RAM, and full-speed 2.86 MHz execution from ROM).
  - Integrated **ZipGS Accelerator** emulation with support for ZipGS software register unlocks ($C058–$C05F).
  - Selectable CPU Speeds via OSD: 2.8 MHz (Stock), 3.6 MHz, 4.8 MHz, 7.2 MHz, and 14.3 MHz (hardware-validated up to 14.3 MHz with write back-pressure, cache write-forwarding, and clock_divider fast-escape gates).
  - ZipGS registers can be disabled in the OSD for a pure stock IIgs configuration while maintaining the host-only turbo option.
  - Cycle-exact memory path using the custom `sdram_burst` ch3 single-word read channel to prevent cache stalls at 2.8 MHz (fixing audio/visual timing issues in highly-optimized demos).
  - Speed-regulating IWM (Integrated Woz Machine) hold-off logic: accessing floppy registers ($C0E0–$C0EF) drops the speed to native for ~2ms, ensuring reliable floppy disk write/read operations when CPU is accelerated.
- **System Memory**:
  - 128KB fast motherboard RAM (Banks `$00–$01`).
  - OSD-configurable Fast RAM expansion (**OSD → System → Fast RAM**: `8 MB`, `4 MB`, `1.25 MB`, `1 MB (ROM3)`, or `256 KB (ROM1)`, triggering an automatic cold reset on change).
  - 128KB slow RAM (Banks `$E0–$E1`) with Shadow Register (`$C035`) and `CYAREG[4]` all-bank shadowing control.
- **Display & Video Graphics Controller (VGC)**:
  - Cycle-exact Video Graphics Controller (VGC) and Mega II display subsystem.
  - Emulates all Apple II/IIgs video modes:
    - Text (40 & 80 column modes).
    - Low-Res (GR) & Double Low-Res.
    - Hi-Res (HGR) & Double Hi-Res (DHR) graphics.
    - Super Hi-Res (SHR) graphics (320x200 & 640x200 modes, up to 16 colors per line from 16 customizable palettes of 256 colors).
  - Cycle-exact Floating Bus ("vaporlock") implementation, mid-scanline Apple II / Super Hi-Res hybrid beam-racing (`NEWVIDEO[7]` / per-line `SCB[7]`), and Mega II `$C041`/`$C046`/`$C048` `AN3`-edge interrupt latches for legacy and demo software compatibility.
  - Color-accurate 16-color Double Hi-Res (DHR) decoding with AppleColor RGB decode, honoring the NEWVIDEO[5] monochrome toggle.
  - Fixed horizontal first-byte truncation for pixel-perfect Double Hi-Res rendering.
  - PAL (50Hz) and NTSC (60Hz) display timing (PAL scanline timings selected via LANGSEL register bit 4; see "50 Hz (PAL)" below).
  - OSD → Video: Monitor (Color RGB, Composite `$C021`, Mono White, Mono Green, Mono Amber), Aspect ratio (Original, Full Screen, ARC1/ARC2), Scale (Normal, V-Integer, Narrower/Wider HV-Integer), Vertical crop (Off, 216p(5x)) and Scandoubler Fx (None, HQ2x, CRT 25/50/75%). These change the picture at once, with no reset.
    - The picture has the real IIgs border: 6 Mega II cycles each side of the 40-cycle picture, the same in every mode. The Apple II modes are sent as 728 × 240 (NTSC) or 728 × 290 (PAL) at 14.318 MHz; Super Hi-Res as 832 × 240/290 at 16.36 MHz (16 pixels per cycle, as on hardware), so the border doesn't change width when a program switches modes. Original is the true shape: 13:10 for NTSC and 481:372 for PAL.
    - The scandoubler also turns on with `forced_scandoubler=1` in MiSTer.ini (31 kHz VGA monitors), and MiSTer.ini / OSD gamma tables apply.
    - On HDMI, leave Scandoubler Fx at None for the biggest integer picture: the scaler sees the doubled 480 lines, so V-Integer at 1080p drops from 4× to 2×, and Vertical crop is off.
    - Vertical crop works on 1080p HDMI. NTSC keeps 216 of the 240 lines, so V-Integer goes from 4× to 5× and only border is removed. PAL keeps 270 of 290 lines (3× to 4×), because 216 lines would cut the picture.
- **Audio Subsystem**:
  - Accurate emulation of the Ensoniq ES5503 Digital Oscillator Chip (DOC) with 32 oscillators, 64KB dedicated wave RAM, Apple IIgs analog DAC soft-knee volume curve, ES5503 `$E2` (`A/D`) live 8-bit audio digitizer input via the DE10-Nano `LTC2308` ADC, and SoundGLU `$C03C` RC master volume control.
  - Per-round sample-and-hold mixer keeps voice loudness uniform across all `$E1` active-oscillator counts, paired with an AC-coupled `$C030` Apple II speaker circuit.
  - OSD → System → Audio Output: **Auto (Stereo/Mono)** (plays mono titles centered on both channels and switches automatically to stereo when `CA0` stereo voices play), **Stereo Card** (strict `CA0` left/right routing), or **Mono (Stock IIgs)**.
  - OSD → Sound & MIDI:
    - **Sound Card**: **Phasor (12-Voice)**, **Mockingboard**, or **Echo+** expansion sound card in **Slot 4** or **Slot 5** (dual R6522 VIAs, four AY-3-8913 PSGs, dual Silicon Systems SSI-263AP speech synthesizer sockets at `$Cn40` & `$Cn20` with `$Cn60` dual-write broadcast and automatic centered-mono to Left/Right stereo speech panning, plus Mockingboard Sound/Speech I Votrax SC-01A phoneme & 4-level inflection compatibility on `VIA1 ORB`/`CB1`, with selectable `100%`–`25%` card volume).
    - **MIDI Interface**: **Apple MIDI** (31,250 bps external 1 MHz `TRxC` on IIgs Modem Slot 2 or Printer Slot 1 with concurrent 1 kHz BRG timer) or **Passport / Yamaha Apple II MIDI Card** (MC6840 PTM + MC6850 ACIA in Slot 2 or Slot 4), routed directly to MiSTer **mt32-pi** (mixed over stereo I2S) and/or MiSTer's Linux/USB MIDI UART (`UART Mode: MIDI`).
- **Input, Networking & Peripherals**:
  - Apple Desktop Bus (ADB) controller simulation supporting keyboard, mouse, GEOS/raw-ADB mouse & keyboard SRQ modes, and ROM 01/03 KeyGLU protocol.
  - Caps Lock LED feedback to physical/host keyboard LEDs.
  - Two-player game port support across all four axes (`PDL0–PDL3`) and four switch inputs (`SW0–SW2` active-high at `$C061–$C063`, `SW3` active-low at `$C060`), supporting digital D-pads, analog sticks, paddle dials (Fire 1–4 / A|P, B, Y, X layouts), and hardware DE-9 SNAC digital joysticks (**OSD → System → User Port**).
  - Built-in IIgs Modem & Printer serial ports (up to 115,200 baud, including Z8530 `WR14` local loopback & auto-echo and automatic `mister_printerd` routing), an optional Slot 2 Apple Super Serial Card (SSC with `$C800` `Ctrl-A` command ROM), and an M10K-backed USRobotics Courier HST Dual Standard Telnet modem.
  - **Uthernet II** W5100 Ethernet card selectable across **Slots 1–5** (**OSD → System → Uthernet II**).
  - Automatic NVRAM persistence for the 256-byte PRTC PRAM and 64-byte TransWarp GS Xicor X2444 SRAM/EEPROM whenever modified.
- **System Configuration**:
  - Dynamically selectable ROM versions (ROM Version 1 vs. ROM Version 3) via the OSD menu, triggering a clean automatic cold reset on change.
  - Warm Reset (F11 / Ctrl+Reset) and Cold Reset (Ctrl+OpenApple+Reset) support.

## Disk Drive Support & File Formats

The core emulates the standard Apple IIgs disk subsystem, supporting three distinct types of disk interfaces across the core's expansion slots:

### 1. ProDOS & Extended SmartPort Hard Disks (Slot 7)
* **OSD Mapping**: `S0` (Unit 1) and `S1` (Unit 2) on the main menu, plus **System → Hard Disk 3** (`P2S7`, Unit 3) and **System → Hard Disk 4** (`P2S8`, Unit 4).
* **Purpose**: High-capacity mass storage for GS/OS, multi-volume setups, and large game collections (e.g., Total Replay).
* **Supported File Formats**:
  * **`.hdv`**: Raw ProDOS hard drive images.
  * **`.po`**: ProDOS-ordered disk images.
  * **`.2mg`**: 2IMG disk images (including >32 MB SmartPort/HFS/ProDOS volumes and locked/read-only `.2mg` files).
  * **`.iso` / `.img`**: Read-only optical CD-ROM / raw block images and Apple Partition Map (APM) / hybrid ISO-9660 multi-partition images (automatically exposing up to 4 bootable/mountable HFS, ProDOS, and ISO-9660 partitions across free Slot 7 SmartPort units directly in FPGA hardware on stock `Main_MiSTer`).
* **Key Features**:
  * Implements both the classic ProDOS block entrypoint (`$C70A`) and the Apple IIgs **SmartPort / Extended SmartPort** protocol (`$C70D`), supporting up to **4 mounted volumes**, **32-bit block addressing** (>32 MB volumes), and **24-bit cross-bank DMA** across all RAM banks.
  * Auto-boots on startup through the system's expansion slot boot ROM scan sequence (`$C700–$C7FF`), and hides the card signature cleanly when no hard disk is mounted.
  * Does not require a reset after mounting to boot, and enforces write protection for read-only or `.2mg`-locked images.

### 2. 3.5" Floppy Drives (Slot 5)
* **OSD Mapping**: `S2` (**WOZ 3.5 D1**) and `S5` (**WOZ 3.5 D2**).
* **Supported File Formats**:
  * **`.woz`**: WOZ 1.x and 2.x flux-level disk images (400K single-sided and 800K double-sided GCR on both Drive 1 and Drive 2, including WOZ `INFO[3]` cross-track angular phase synchronization and WOZ 2.1/3 `FLUX`-to-`BITS` write promotion; recommended for maximum accuracy and copy-protected titles).
  * **`.po` / `.2mg` / `.dsk` / `.dc42`**: ProDOS-ordered, 2IMG, and 800K DiskCopy 4.2 disk images (Drive 1 `S2` and Drive 2 `S5`, converted to WOZ in RAM by MiSTer Main with per-track write-back, in-core 3.5" disk formatting support, and `.dc42` header checksum updates).
* **Key Features**:
  * Full read, write, and in-core disk formatting support (including formatting blank/unmapped WOZ1 & WOZ2 tracks, automatic IEEE `CRC-32` header updates, and pre-swap dirty-track flushing when opening the OSD).
  * Emulates the Apple 3.5" drive's internal microcontroller, supporting the SmartPort protocol over the IWM bus (using registers `$C0EC`/`$C0ED` and REQ/BSY handshaking).
  * Emulates variable track layout bit-densities across five speed groups (e.g., 75,136 bits for outer tracks down to 51,200 bits for inner tracks).
  * Supports write-protect SENSE status detection.
  * Speed-regulating IWM access throttle: accessing Slot 5 register range `$C0E0–$C0EF` automatically drops the CPU speed to native speed to prevent write timing issues even when the core is accelerated.
  * Saves modified BRAM track data back to the SD card dynamically on track seek or disk unmount.

### 3. 5.25" Floppy Drives (Slot 6)
* **OSD Mapping**: `S3` (**WOZ 5.25 D1**) and `S6` (**WOZ 5.25 D2**).
* **Supported File Formats**:
  * **`.woz`**: WOZ 1.x and 2.x flux-level disk images (supported on both Drive 1 and Drive 2, including WOZ 2.1/3 `FLUX`-to-`BITS` write promotion; supports complex copy-protection, half-tracking, and weak bits).
  * **`.dsk` / `.do` / `.po` / `.nib` / `.2mg`**: Sector-level and nibble disk images (Drive 1 `S3` and Drive 2 `S6`, converted to WOZ in RAM by MiSTer Main with per-track write-back).
* **Key Features**:
  * Full read, write, and in-core disk formatting support (including formatting blank/unmapped WOZ1 & WOZ2 tracks, automatic IEEE `CRC-32` header updates, and pre-swap dirty-track flushing when opening the OSD).
  * Emulates head positioning, stepper motor phase transitions, and track writes using block RAM (BRAM).
  * Hardware-level support for half-tracks (`track_id = qtrack - 2` logic) and weak bits to ensure compatibility with classic protected software (such as *Lode Runner*).
  * Saves modified track data back to the SD card on track seek or disk unmount.

## Serial & Modem

Serial port selection and virtual modem options live under **OSD → Serial & Modem**:

- **Serial Port**:
  - **IIgs Modem (S2)** / **IIgs Printer S1** — the IIgs's built-in serial ports (300–115,200 baud).
  - **Super Serial S2** — an Apple Super Serial Card (SSC) in Slot 2 (including both the `$C200` slot ROM and the 2 KB `$C800–$CFFE` `Ctrl-A` command ROM), with **SSC Speed** set to either **57.6K Turbo** (scales 19.2K to 57.6K while keeping `4'h0` 115.2K intact) or **Stock (19.2K)**. Useful for 8-bit Apple II terminal and BBS software (GBBS Pro, ASCII Express, older ProTERM setups) that expects a Slot 2 Super Serial Card rather than the built-in IIgs port, or when you want simultaneous hardware RTS/CTS flow control and DTR hangup/busy-out (the built-in IIgs port shares a single handshake pin for both).
- **Modem**:
  - **Direct UART** *(default)* — routes the selected serial port straight to MiSTer's `/dev/ttyS1` UART (so `PR#2`, raw `MidiLink`/tty setups, null-modem cables, `mister_printerd`, and external hardware modems work out of the box; kept isolated from Linux when MiSTer `UART Mode` is `None`).
  - **USR Courier HST** — connects the selected serial port to a full M10K-backed USRobotics Courier HST Dual Standard Telnet modem (`S00–S44` registers, `Sr.b=n` bit commands, warm-reset-persistent `&W0`/`&W1`/`Y0`/`Y1` NVRAM profiles, `&F0–&F2` templates, 4-slot `&Z0–&Z3` hostname/number phonebook with `ATDSn`/`ATDL`, `ATI0–ATI11`/`AT&V`/`AT$`/`AT&$`/`ATS$`/`ATD$` screens, `&H`/`&I` hardware RTS/CTS & software XON/XOFF flow control, `&N0–&N14` speeds up to `16800/ARQ/HST`, and `&T` loopback/self-test modes) through MiSTer's `MidiLink` service (returns `NO DIAL TONE` if `UART Mode` is `None`).
- **Incoming Calls**: **Ring / ATA**, **Auto-Answer**, or **Off** when using the virtual modem.

### Calling a Telnet BBS on MiSTer
1. In MiSTer's system menu (press **F12**, then right arrow to the Linux/system side), set **UART Mode** to **Modem**.
2. In the Apple IIgs core menu, open **Serial & Modem** and set **Modem** to **USR Courier HST**.
3. In your terminal program (for example, ProTERM 3.1 with *Apple IIgs Modem Port (57.6K)* or *Apple Super Serial Card — Slot 2*, and modem *USRobotics Courier HST*), dial with `ATDT host:port`.
   - For older Apple II dialers that don't allow `:`, you can also use `*` or `-` (e.g. `bbs.example.com*23`, `192*168*1*10*6502`, or `010-000-002-015-2323`), or 1–3 digit `MidiLink.DIR` speed-dial numbers (`ATDT 1`).

## Keyboard Mappings

* **F11** / **Ctrl+F11** - Reset (Warm)
* **Ctrl+OpenApple+F11** - Cold Reset
* **Left/Right Alt** - Open Apple / Command
* **Windows/Menu** - Solid Apple / Option

## ROM Generation

Apple's ROM cannot be redistributed, so it is not included here — you must supply
your own. **This step is required before building the core or the simulator:** the
RTL reads the character ROM at elaboration time, so neither Quartus nor Verilator
will build until you have run it.

1. Obtain the `apple2gs.zip` MAME ROM package (0.286 or compatible).
2. Place it in the `roms/` directory.
3. Run:

```bash
cd roms
make
```

This produces four files, none of which are committed to the repository:

| File | Purpose |
|------|---------|
| `vsim/boot.rom` | ROM Version 3 (256K) — the default |
| `vsim/boot1.rom` | ROM Version 1 (128K) |
| `chr.mem` | Character ROM, read by `rtl/vgc.v` (Quartus resolves it from the repo root) |
| `vsim/chr.mem` | The same character ROM (Verilator resolves it from `vsim/`) |

To run on real hardware, place `boot.rom` and/or `boot1.rom` on the root of your
MiSTer SD card or in `/media/fat/games/Apple-IIgs/`. You can switch between ROM
versions dynamically using the MiSTer OSD menu.

## Installing on MiSTer

Copy from [`releases/`](releases/) to your SD card:

| File | Destination |
|------|-------------|
| `Apple-IIgs_<date>.rbf` | `/media/fat/_Computer/` |
| `Apple-IIgs.RAM` | `/media/fat/games/Apple-IIgs/` |

...along with the `boot.rom` / `boot1.rom` you generated above.

### Saving settings (PRAM / NVRAM)

The IIgs keeps its control-panel settings in battery-backed PRAM. To persist
them across reboots, mount `Apple-IIgs.RAM` via **System → PRAM NVRAM** in the
OSD; it is then remounted automatically on later runs. Use **Save NVRAM** to
write your settings and **Load NVRAM** to restore them.

MiSTer does not create this file for you, which is why a blank one ships in
`releases/`. It is 1024 bytes — two 512-byte blocks, because ROM1 and ROM3 use
incompatible PRAM layouts and each gets its own block. A zero-filled file is
expected: the ROM's PRAM checksum fails on a blank block and the firmware simply
re-defaults itself, so a fresh file cannot brick anything.

### 50 Hz (PAL)

The core implements true 910-pixel / 312-line 50 Hz PAL video timing (with unstretched 1.023 MHz `PH0` and centered 290-line visible framing), selected via `LANGSEL` (`$C02B`) bit 4 or the Apple IIgs Control Panel **Display → 50 Hz** setting.

## Development & Simulation

The core can be simulated with Verilator. Build and run it from the `vsim/`
directory (the relative paths in the RTL depend on that being the working
directory), after generating the ROMs as described above:

```bash
cd vsim
make
./obj_dir/Vemu            # ROM3 (default)
./obj_dir/Vemu --rom 1    # ROM1
```

Run `./obj_dir/Vemu --help` for the full option list, including disk mounting,
screenshots, and scripted keyboard/mouse input.

`vsim/regression.sh` boots a set of known-good disk images and compares the
resulting frames against the golden screenshots in `vsim/regression_images/`.
Note that the disk images it needs are not distributed with this repository.

See `CLAUDE.md` for build commands, simulation run parameters, keyboard/mouse
input injection, and the optional `DEBUG_*` tracing macros.

## Credits & Contributors

This Apple IIGS core is the result of dedicated collaboration and builds upon excellent prior artwork, emulator codebases, and hardware simulation research.

### Core Developers & Contributors
* **Pierre Cornier** ([@pcornier](https://github.com/pcornier))
* **Steven A. Wilson** ([@steven-a-wilson](https://github.com/steven-a-wilson))
* **Alan Steremberg** ([@alanswx](https://github.com/alanswx))
* **Frank Bruno** ([@fbruno](https://github.com/fbruno))
* **Jim Gregory** ([@jimmystones](https://github.com/jimmystones)) — Debugger support and enhancements

### Reference Software Emulators
We are deeply grateful to the authors and maintainers of the following emulators, whose implementations, research, and source code served as invaluable references for achieving cycle-exact accuracy:
* **[Clemens IIGS](https://github.com/samkusin/clemens_iigs)** by Sam Kusin — Modern Apple IIgs emulator providing a robust reference backend and debugger.
* **[KEGS (Kent's Emulated GS)](http://kegs.sourceforge.net/)** by Kent Dickey — The gold standard, cycle-accurate reference for Apple IIgs emulation.
* **[GSplus](https://github.com/digarok/gsplus)** by digarok & the GSplus community — Modernized cross-platform fork of KEGS.
* **[GSSquared](https://github.com/jawaidbazyar2/gssquared)** by Jawaid Bazyar — Cross-platform emulator covering both 8-bit and 16-bit Apple II architectures.
* **[MAME](https://github.com/mamedev/mame)** by the MAMEdev team — Detailed driver reference for Apple IIGS hardware components.
* **[AppleWin](https://github.com/AppleWin/AppleWin)** by the AppleWin team — Reference implementation for legacy Apple IIe-style disk controllers.

### Test Suites & Diagnostics
* **[SingleStepTests 65816 CPU Tests](https://github.com/SingleStepTests/65816)** by Tom Harte & the SingleStepTests community — JSON-based single-step instruction tests used to verify cycle-accurate CPU behavior.
* **FloatBus Vaporlock Test** by arekkusu — A sophisticated test harness that captures the floating bus scanout state to validate cycle-exact Mega II and video synchronization.

### Demos & Vaporlock Software
We thank the authors of the classic and modern demos whose hardware-pushing tricks set the bar for this core's cycle accuracy:
* **TextFunk** (Jason Andersen "TextFunk Viewer", 2018) — A highly demanding beam-racing demo that reads video registers at precise scanline alignments.
* **FTA (Free Tools Association)** — Developers of iconic Apple IIGS demos (such as *Nucleus*) whose advanced display, timing, and audio tricks served as essential compatibility targets.

### Hardware & Core Foundations
* **[SNES VHDL 65C816 CPU Core](https://github.com/MiSTer-devel/SNES_MiSTer)** by [srg320](https://github.com/srg320) — The foundational VHDL 65C816 microprocessor implementation upon which this Apple IIGS core's CPU was adapted.

## License

This core is released under the **GNU General Public License v3.0 or later**.
See [LICENSE](LICENSE) for the full text.

It incorporates GPL-licensed work from several upstream projects, which is what
fixes the license at GPLv3:

| Component | Origin | License |
|-----------|--------|---------|
| `sys/` | MiSTer framework (Alexey Melnikov, Till Harbaum) | GPL-2.0+ / GPL-3.0+ |
| `rtl/65C816/` | [SNES_MiSTer](https://github.com/MiSTer-devel/SNES_MiSTer) 65C816 by srg320, converted to SystemVerilog | GPL-3.0+ |
| `rtl/scc8530.v` | minimigmac SCC, substantially reworked for the IIgs | GPL-3.0+ |
| `rtl/sdram*.sv` | Sorgelig | GPL-3.0+ |
| `rtl/uart/` | Gisselquist Technology | GPL-3.0 |
| `rtl/hdd.v`, `rtl/roms/hdd.a65` | AppleWin HDD controller | GPL-2.0+ |

The Verilator simulator in `vsim/` additionally bundles Dear ImGui, ImPlot,
ImGuiFileDialog and dirent (MIT), fmt (MIT), stb_image_write (public domain),
and the Verilator runtime (LGPL-3.0 / Artistic-2.0). These are simulation-only
and are not part of the FPGA core.

**No Apple ROM content is distributed with this repository.** You supply your
own; see [ROM Generation](#rom-generation).
