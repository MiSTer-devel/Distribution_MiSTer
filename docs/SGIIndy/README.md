# SGI Indy for MiSTer

An FPGA recreation of the **Silicon Graphics Indy** (IP24) workstation for the
[MiSTer](https://github.com/MiSTer-devel/Wiki_MiSTer/wiki) platform. It runs
SGI's own boot PROM and **IRIX 5.3**: the Indigo Magic desktop, X11, and IRIS GL
programs drawn by a reimplementation of the Newport (XL) graphics board.

## What works

| | |
|---|---|
| **PROM** | SGI PROM Monitor 5.3 (IP24): the graphical System Maintenance Menu, the Command Monitor, `hinv`, booting from disk and CD |
| **IRIX 5.3** | boots to multi-user and the graphical login in about 90 seconds; installs from the IRIX 5.3 CD onto a blank disk image - see [Installing IRIX](docs/installing-irix.md) |
| **Desktop** | X11 and the Indigo Magic desktop (4Dwm, the Toolchest, file manager, Console), keyboard and mouse |
| **Graphics** | Newport with REX3, VC2, two XMAP9s, two CMAPs and the Bt445 RAMDAC, 24 bitplanes (`gfxinfo`: NG1 revision 4, REX3 revision B). X drawing, the IRIS GL demos (`ep`, `bongo`) and the xlock screen savers |
| **CPU** | MIPS R4600 at 50 MHz with its FPU, 16 KB instruction and 16 KB data caches |
| **Memory** | 32, 48, 64 or 128 MB |
| **Storage** | the WD33C93 SCSI controller with two disks (SCSI IDs 1 and 2) and a CD-ROM drive (SCSI ID 6), all as image files on the SD card |
| **Clock** | the Dallas DS1386 real-time clock, set from the MiSTer's clock at every start |
| **Network** | the integral Ethernet (`ec0`, SEEQ 80C03 behind HPC3) on the MiSTer's eth0, eth1, a macvlan or tap0 (OSD *Network interface*); IRIX pings, telnets and FTPs at about 2.3 MB/s each way. Needs a Main_MiSTer with the SGI Indy support (`support/sgi`, not yet in the official MiSTer) |
| **Sound** | the HAL2 audio processor fed by HPC3's PBUS DMA: the PROM's startup chime, and IRIX's audio (`kdsp_a2`) at 48 kHz stereo through the MiSTer's audio output, with IRIX's volume control |

### Not there yet

- **Sound input and digital audio**: the analogue and AES inputs record
  silence, and the AES output goes nowhere.
- **Saved PROM settings**: the PROM's environment (`setenv`) is not kept when
  the core is reloaded. The defaults boot from the disk at SCSI ID 1, which is
  all IRIX needs.
- **Speed**: the CPU has no second-level cache and its memory is the DE10-Nano's
  DDR3 behind the HPS bridge, so IRIX runs noticeably slower than a real Indy.
  GL animation is slow, and the display is refreshed internally at about 27 Hz
  (the MiSTer scaler converts it to your HDMI mode).
- Parallel port, ISDN, video capture (VINO) and IndyCam are not implemented.

### Fixed since the first release

**IRIX 6 shutdown used to wait for ever.** "The system is shutting down"
stayed on screen because the kernel was waiting for the power to go away and
the core never switched it off. Since build 60 the shutdown ends at
the PROM's "Okay to power off" dialog or a dark purple screen (see *Using
IRIX*).

**IRIX 6.5.22 panicked at every boot.** Unloading a kernel module ran code in
mapped kernel space (KSEG2) with 64-bit addressing on, and the CPU fetched it
as if it were unmapped. Fixed; 6.5.22 boots to the desktop.

**IRIX 6.5 had no sound, then hung playing one.** Its audio driver reads back
AES registers the core did not keep, and parks a clock generator the core
treated as stopped. Both fixed; sound plays under 6.5 and 5.3.

**Every disk appeared eight times.** Each SCSI disk answered for all eight
logical units, so `hinv` and the desktop listed it at LUN 0 to 7. Units 1-7 now
report "no device".

**IRIX 6.2 called every CD an audio CD.** The CD-ROM drive returned an empty
table of contents. It now reports one data track, and 6.2, 6.5 and 5.3 all
mount the disc at `/CDROM`.

**CD reads could come back with a byte wrong.** Installing IRIX from the CD,
`inst`'s checksums caught one file with the last word of a disk block damaged,
the same way every time. The SCSI controller could take a byte before the
drive's buffer was ready; that is fixed (the file now copies off the CD
bit-identical). Keeping a backup copy of your disk image is still wise.

## Requirements

- A DE10-Nano (MiSTer). **No SDRAM module is needed** - the core uses only the
  board's DDR3.
- A USB keyboard and mouse.
- A disk image with IRIX 5.3 on it, or the IRIX 5.3 CD image to install one.

## Installing the core

Copy two files from [`releases/`](releases/) onto the MiSTer's SD card:

```
releases/SGIIndy_<date>.rbf   ->  /media/fat/_Computer/SGIIndy_<date>.rbf
releases/boot.rom             ->  /media/fat/games/SGIIndy/boot.rom
```

**Create `games/SGIIndy` yourself, and spell it exactly that way.** MiSTer does
not create the folder, and it finds the PROM by that name. Without `boot.rom`
the machine has no firmware and the screen stays dark, with no error anywhere.
`boot.rom` is SGI's IP24 PROM, version 5.3 (`ip24prom.070-9101-011`); the core
loads it automatically at every start, and **Load ROM** in the OSD replaces it
for one session.

Disk and CD images go in the same folder, `/media/fat/games/SGIIndy/`.

### More than one Indy on the same network

You can skip this unless you run the core on two or more MiSTers on one
network at the same time. Every core without a `boot1.rom` uses the same
built-in Ethernet address, `08:00:69:12:34:56`, and two machines with one
address clash on the network. To give a MiSTer its own address, run
[`tools/make_boot1_rom.py`](tools/make_boot1_rom.py) once on that MiSTer
(it has Python 3):

```
python3 make_boot1_rom.py
```

The script picks a random address under SGI's prefix (`08:00:69:xx:xx:xx`),
prints it, and writes it to `/media/fat/games/SGIIndy/boot1.rom`. On a PC, run
`python3 make_boot1_rom.py boot1.rom` and copy the file to that folder. The
address takes effect the next time the core loads. In the PROM's command
monitor, `printenv eaddr` shows it.

Keep the file once it is written. The script will not replace an existing one
unless you pass `--force`, and `--show` prints the address a file holds. A new
address looks like a new machine to IRIX and to the rest of your network.

## Getting IRIX running

[docs/installing-irix.md](docs/installing-irix.md) walks through both ways:

- **Install from the CD**: an empty disk image at SCSI ID 1, the IRIX 5.3 CD
  image at SCSI ID 6, and the PROM's *Install System Software*. The guide covers
  partitioning the empty disk with `fx`, what `inst` asks, and the first boot.
- **Bring an installed disk**: any raw image of an Indy system disk with IRIX
  5.3, for example one installed under an emulator. MAME's `.chd` files have to
  be converted to a raw image first.

Then mount the system disk at **SCSI ID 1** and choose *Start System*, or just
wait: the PROM boots it on its own.

## OSD options

The menu follows the [OSD standard for computer cores](https://github.com/danifunker/hp9000-715_MiSTer/blob/master/docs/osd-standard.md):
the media and Memory on the top page, everything else on numbered pages.
**Media and the Input page act at once; every other setting waits for the next
reset.** While a setting differs from what the machine is running, the top page
shows *Changes pending*; **Apply and reset** resets the machine with the new
settings (so does any other reset). Shut IRIX down first - see below.

| Page | Option | |
|---|---|---|
| top | **Pri. disk (ID 1)** | the system disk. A raw disk image (`.img`); the PROM boots from this ID |
| top | **Disk (ID 2)** | a second disk |
| top | **CD-ROM (ID 6)** | the CD-ROM drive: an ISO image of an SGI CD (`.iso`) |
| top | **Load ROM** | a different boot PROM image for this session; `boot.rom` is loaded at every start |
| top | **Memory** | 32 (the default), 48, 64 or 128 MB. IRIX 6.5 wants 64 or more |
| top | **Network interface** | which of the MiSTer's interfaces `ec0` uses: *eth0* (the default), *None* (a pulled cable), *eth1*, *macvlan* (eth0 with the Indy's own MAC) or *tap0*. Acts at once; needs the matching Main_MiSTer |
| P1 Machine | **Primary caches** | *On*; *Off* runs uncached and is only useful for debugging |
| P2 Video | **Display** | *Graphics* (Newport) or *Serial console*: with no graphics board the PROM and IRIX use the serial console on the MiSTer's UART pins |
| P2 Video | **Aspect ratio** | how the scaler fits the picture |
| P2 Video | **Scale** | *Normal* scales to the screen at the aspect ratio; *V-Integer* and the two *HV-Integer* modes show the 1280x1024 desktop at a whole multiple (1x at 1080p and 1440p, 2x at 2160p). Acts at once |
| P3 Input | **Swap Alt/Win keys** | *Yes* swaps the left and right Alt and Win keys |
| P4 Audio | **Audio** | *On* fits the HAL2 audio processor. *Off* makes the machine report no audio hardware, so the PROM plays no chime and IRIX loads no audio driver |

A debug build (`SGIINDY_DEBUG` defined) adds **P9 Debug** with the bring-up
instruments: the frame buffer's raw colour indices, UART test patterns, and the
switches for the SCSI DATA IN look-ahead and guard and the two prefetch buffers.

The disk slots are remembered: whatever is mounted is mounted again the next
time the core starts. Settings are kept in `config/SGIINDY_v1.CFG`; the older
`SGIINDY.CFG` is not read, because the Memory list changed order.

## Using IRIX

- **Shut down before you reset or leave the core.** IRIX keeps filesystem
  changes in memory; use *System > Shut Down* from the Toolchest, or type
  `init 0` as root, and wait for the machine to power itself off. An Indy's
  power supply is under software control, so IRIX 6 ends its shutdown by
  switching the power off; the core shows that in one of two ways, either
  the PROM's "Okay to power off the system now. Press any key to restart."
  dialog (a key then reboots) or a plain dark purple screen. Both mean the
  disk is safe; to start again use *Apply and reset* in the OSD or reload the
  core. IRIX 5.3 shows the "Okay to power off" dialog. A reset in the middle
  of a session can leave the root filesystem needing a long `fsck` on the next
  boot.
- **Back up your disk image.** Keep a copy of a freshly installed image; it is
  the quickest way back from a damaged filesystem.
- **Sound on an existing IRIX image needs one step.** IRIX links its audio
  driver into the kernel only if the audio hardware answers when the kernel is
  built, and images set up on earlier versions of this core (which reported no
  audio) have a kernel without it. With *Audio* on, log in as root, run
  `/etc/autoconfig -f`, and reboot (`init 6`). A fresh install includes it.
- The display is 1280x1024; the MiSTer scaler fits it to your screen.
- The keyboard and mouse are MiSTer's USB devices, presented to IRIX as the
  Indy's PS/2 keyboard and mouse.

## Building from source

**The FPGA.** Quartus Prime Lite **17.0.2**, the standard MiSTer flow: open
`sgiindy.qpf` and compile, or run

```sh
bash scripts/build.sh
```

(Quartus is looked for in `C:\intelFPGA_lite\17.0`; set `QUARTUS_BIN` in
`scripts/local.env`, copied from `scripts/local.env.sample`, for anywhere
else.) It runs synthesis, fit, assembly and timing analysis and leaves
`output_files/sgiindy.rbf`. Quartus compiles the CPU's VHDL directly. The
project's fitter seed is the one the released bitstream met timing with. The
core's version in the MiSTer menu is the build date, and the date is part of
the logic, so a build made on another day is a new fit that has to meet
timing on its own: check `reports/summary.md`.
`SEED=5 BUILD_DATE=260928 bash scripts/build.sh` on the Linux build machine
that made it rebuilds the released bitstream bit for bit (Quartus on Windows
places the same inputs differently).

**The build report.** `scripts/build.sh` finishes by writing
[`reports/`](reports/summary.md): device use, the timing slack of every clock in
every check, and the logic used by each block of the machine, for the bitstream
it just built. It is committed with each release, so the report for the
bitstream in `releases/` is always in [`reports/summary.md`](reports/summary.md).

**Simulation.** The machine and each of its blocks run under Verilator 5 - the
PROM booting to its menu, the graphics engine against a model of the real chip,
the SCSI, DMA, cache and memory paths. The CPU's VHDL is lowered to Verilog for
Verilator with GHDL's synthesis plugin (`tools/gen_r4300_verilog.sh`), and the
bare-metal tests need a big-endian MIPS cross compiler.
[`tests/README.md`](tests/README.md) lists every test and what it proves, and
[`docs/reference/simulation.md`](docs/reference/simulation.md) describes the
harness.

## Documentation

[`docs/README.md`](docs/README.md) is the index: the address map, the chipset,
the CPU, the boot PROM, the MiSTer integration, and the design notes on how each
part of the machine was built and verified.

## Credits

- The MiSTer framework and core template: the
  [MiSTer-devel](https://github.com/MiSTer-devel) project.
- The CPU: the MIPS core of the MiSTer
  [Killer Instinct](https://github.com/MiSTer-devel/Arcade-KillerInstinct_MiSTer)
  arcade core, itself derived from the [N64](https://github.com/MiSTer-devel/N64_MiSTer)
  core's R4300i. `rtl/cpu/r4300/UPSTREAM.md` records every local change.
- The SCSI target from the MiSTer MacLC core.
- The DE1-based SGI reverse-engineering work this core grew out of: OzOnE.
- IRIS, the SGI Indy emulator, used throughout as the reference model and as the
  source of the bare-metal MIPS CPU test suite.
- MAME's `indy_indigo2` driver, as a further reference.

## Licence

**GPL-3.0** - see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md), which also
lists the third-party code in this repository and its origins.

`releases/boot.rom` and `roms/IP24_Indy/` hold SGI's boot PROM. It is SGI's
copyrighted firmware and is **not** covered by this repository's licence; see
[`NOTICE.md`](NOTICE.md).
