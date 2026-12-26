# Power Macintosh 7300 for MiSTer

The Apple Power Macintosh 7300, a PowerPC 604 Macintosh from 1997, on the MiSTer. It runs Apple's own ROM, Mac OS
7.5.3 to 9.1 and Debian Linux.

## Hardware

| Part | In the core |
|---|---|
| CPU | PowerPC 604 compatible, 70 or 100 MHz, with FPU and MMU |
| CPU caches | 64 KB instruction, 16 KB data (a real 604 has 16 KB of each) |
| L2 cache | 128 KB (a real 7300 has 256 KB) |
| Memory | 16, 28, 60 or 124 MB: up to the SDRAM module's size less 4 MB, which hold the ROM |
| Chipset | Hammerhead (memory), Bandit (PCI), Grand Central (I/O, DMA, interrupts) |
| Video | Apple's built-in Control video, 4 MB of VRAM, up to 1152 x 870, 256 colours to millions |
| SCSI | MESH: two hard disks (IDs 0 and 1) and a CD-ROM (ID 3) with CD audio |
| Floppy | SWIM3, one drive, read only: 400K, 800K and 1440K images |
| Network | MACE Ethernet, bridged to the MiSTer's network |
| Sound | AWACS, 16-bit stereo output; input from the MiSTer's audio-in jack |
| Serial | the modem port, on the MiSTer's UART |
| Keyboard, mouse, clock, power | Cuda, a 68HC05 running Apple's firmware. The clock is set from the MiSTer's |

The CPU's arithmetic is checked against results recorded on a real 604.

## Software

Each system was started from a disk image with it already installed.

| Operating system | What works |
|---|---|
| Mac OS 7.5.3 | boot from disk, Shut Down |
| Mac OS 7.6.1 | boot from disk, Shut Down, sound, CD-ROM, CD audio, floppies, Ethernet, file sharing with the MiSTer |
| Mac OS 8.5 | boot from disk, Shut Down |
| Mac OS 8.6 | boot from disk |
| Mac OS 9.1 | boot from disk, Shut Down, Ethernet, PPP |
| Debian 7.11 (PowerPC) | boot from disk through BootX, text console, graphical login, Ethernet. Needs 124 MB |

These tests were done with the October 2026 builds. The current files (2026-12-20) were checked with Mac OS 7.6.1 only:
the 70 MHz file by starting it, the 100 MHz file by starting it four times and running two benchmarks
(`docs/MacPPC7300_benchmarks.md`).

## What doesn't work

- Floppy disks can't be written. They show as locked.
- No PCI cards and no external SCSI bus.
- The printer port isn't connected to anything, so there is no LocalTalk.
- Audio input is distorted with a source plugged straight into the jack: the MiSTer's ADC can't read the negative half
  of the signal. Keep the volume low, because a full line level can exceed the ADC's ratings.
  `docs/MacPPC7300_sound.md` has a circuit that should fix it, but it is untested.
- 1280 x 960 and 1280 x 1024 are listed for the 20-inch Multiscan but don't work.
- The L2 cache works, but Apple System Profiler doesn't show it.
- The BlueSCSI CD changer app doesn't find the changer.
- With an NVRAM image mounted, the startup chime may play twice when the core loads.

## What's not tested

- Installing an operating system from its CD.
- Shut Down on Mac OS 8.6.
- MIDI, including the MT32-pi.
- Games with the ADB controllers. Mac OS 7.6.1 finds the GamePad and the MouseStick II.
- 720K floppies.
- Toast and CHD images. ISO and CUE/BIN are tested.
- Sound under Linux.
- The current 100 MHz file on anything but a SuperStation.

## Downloads

In `releases/`:

| File | What it is |
|---|---|
| `MacPPC7300_<date>.rbf` | the core, CPU at 70 MHz. Use this one if unsure |
| `MacPPC7300OC_<date>.rbf` | the same core, CPU at 100 MHz (see below) |

An MGL with `<rbf>_Computer/MacPPC7300</rbf>` loads the newest 70 MHz file, and one with
`<rbf>_Computer/MacPPC7300OC</rbf>` the newest 100 MHz one. The 100 MHz files were named `MacPPC7300_OC_<date>.rbf` until
2026-11-13. Delete or rename any you still have: with one in the same folder, the first MGL loads it instead.

The core also needs Apple's ROM, which is not included here:

| File | What it is |
|---|---|
| `boot0.rom` | the 4 MB Power Macintosh 7300 ROM, version `077D.34F2` |

## Setting up

1. Copy one of the cores to `_Computer/` (or `_Unstable/`) on the SD card.
2. Copy your `boot0.rom` to `games/MacPPC7300/`.
3. Put disk images (`.hda` or `.vhd`), CD images and floppy images in `games/MacPPC7300/`. A hard disk image must be
   of the whole disk, with an Apple partition map, as BlueSCSI uses.
4. Start the core, choose the disk under Pri. disk (ID 0) and set Memory. 124 MB needs a 128 MB SDRAM module, 60 MB
   needs 64 MB or more. The OSD lists every size on every module: one that is too big gives the largest that fits
   (60 MB on a 64 MB module, 28 MB on a 32 MB one), though the OSD still shows the size you chose.
5. Apply and reset.

The CD-ROM drive, Ethernet and file sharing need MiSTer's main program from 2026-10-10 or later. Run your updater if
they are missing.

To keep Open Firmware's and Mac OS's settings (the NVRAM), make an empty 8 KB file, on a PC or on the MiSTer over
ssh, and choose it under Advanced > NVRAM image:

```bash
dd if=/dev/zero of=MacPPC7300.nvr bs=1024 count=8
```

Shut down from Mac OS before loading another core or switching the MiSTer off. Otherwise you can lose data that has
not reached the SD card.

## CPU speed

A real 604 can start up to four instructions per clock. This core mostly runs them one at a time, so it is slower than
a real 7300 on most work. Speedometer 4.02 on Mac OS 7.6.1 (the core's numbers are from the 2026-10-15 build):

| | 70 MHz | 100 MHz | Real 7300/120 |
|---|---|---|---|
| CPU (Quadra 605 = 1) | 3.82 | 5.48 | 7.80 |
| FPU (Quadra 650 = 1) | 5.40 | 7.80 | 14.33 |
| Math | 257 | 370 | 320 |

Both files run the FPGA beyond its rated timing, the 100 MHz one by a lot. Whether a 100 MHz build starts depends on
the build and the board. The current one was tested on a SuperStation. If you get a black screen, a grey screen or a crash while
Mac OS starts, use the 70 MHz file.

## Ethernet, PPP and file sharing

- **Ethernet:** set Network interface to eth0 (it is None by default), then Apply and reset. In Mac OS's TCP/IP
  control panel choose Ethernet and Using DHCP Server.
- **PPP:** set the OSD's UART to PPP at 115200. In Mac OS's Remote Access choose the modem "Null Modem 115200". Tested
  with Mac OS 9.1.
- **File sharing:** put files in `games/MacPPC7300/shared/` and copy them in and out with the BlueSCSI SD Transfer
  app. Files copied to the MiSTer are padded to a multiple of 512 bytes.

## Debian

The tested image holds Mac OS 8.5 and BootX, which starts Linux. Set Memory to 124 MB; with 28 MB the kernel stops as
it starts. In BootX's options turn "Force SCSI ON" off. If the screen stays dark at the graphical login,
Ctrl + Windows + F1 shows the text console.

## Keyboard

| PC key | Mac key |
|---|---|
| Alt | Command |
| Windows | Option |
| Menu | Power: the shut-down dialog, or starts the machine after a Shut Down |
| Alt + Menu | the debugger (MacsBug, if installed) |
| Ctrl + Alt + Menu | restart |

## The OSD

| Page | Option | What it does |
|---|---|---|
| main | Pri. disk (ID 0), Disk (ID 1) | SCSI hard disks |
| main | CD-ROM (ID 3) | the CD image: ISO, Toast, CUE/BIN or CHD |
| main | Floppy disk | a 400K, 800K, 720K or 1440K image, raw or DiskCopy 4.2. Read only, and not remembered |
| main | Load ROM | another ROM in place of `boot0.rom` for this session |
| main | Memory | 28 MB (default), 60, 124 or 16 MB. A size too big for your SDRAM module gives the largest that fits |
| main | Network interface | None (default), eth0, eth1, wlan0 or tap0 |
| main | Apply and reset | resets with the new settings |
| Machine | L2 cache | On (default) or Off |
| Video | Monitor | see below |
| Video | Aspect ratio, Scale | original or full screen; normal or integer scaling |
| Input | Swap Alt/Win keys | swaps Command and Option |
| Input | Controller | an ADB game controller from the MiSTer's joystick: MouseStick II, Firebird, GamePad or SideWinder |
| Input | Stick moves pointer | the analog stick moves the mouse pointer |
| Audio | Use MT32-pi and the options below it | the MT32-pi's synthesizer, ROM and SoundFont |
| Audio | Audio input | Off (default), Mono or Stereo: the audio-in jack as the Mac's sound input (see What doesn't work) |
| Advanced | NVRAM image | the 8 KB settings file |

Settings marked "Changes pending" take effect at Apply and reset.

An MGL can set the memory with `<option name="Memory" value="60MB"/>`. The sizes are written as the OSD shows them.

The 6 MB option of the 2026-11-13 files and older is gone. If you saved 6 or 16 MB with them, choose Memory again: you
may get another size (never a smaller one). Saved 28, 60 and 124 MB settings keep their meaning.

| Monitor | Resolutions |
|---|---|
| 16-inch (default) | 832 x 624 |
| 13-inch | 640 x 480 |
| 12-inch | 512 x 384 |
| 17-inch Multiscan | 640 x 480, 832 x 624, 1024 x 768 |
| 21-inch | 1152 x 870 |
| 20-inch Multiscan | 640 x 480 to 1152 x 870 |

Change a Multiscan's resolution in Mac OS's Monitors control panel.

## For developers

Build with Quartus 17.0. `syn/build.py` makes the two release files (it expects Quartus in its default Windows
folder):

```bash
python syn/build.py 70 build70 --seed 1
```

```bash
python syn/build.py 100 build100 --seed 23
```

The results are `Scratch/build70/MacPPC7300_70.rbf` and `Scratch/build100/MacPPC7300_100.rbf`. At 100 MHz, try every
new build on a board: many don't start.

The source and fitter seed each release file was built from:

| Release file | CPU | Seed | Source commit | CPU clock slack | SHA-1 |
|---|---|---|---|---|---|
| `MacPPC7300_20261220.rbf` | 70 MHz | 1 | 586c29e | -2.521 ns | `35174e05b0106b30c0aed96437b14f3e436e9fe8` |
| `MacPPC7300OC_20261220.rbf` | 100 MHz | 23 | 586c29e | -6.065 ns | `8aeee8a679b79e486422258a7c04748560f97eb8` |
| `MacPPC7300_20261113.rbf` | 70 MHz | 3 | 714002d | -2.504 ns | `90dc7a49f30bcbb4ce8aa6bde0342f1f1f31590a` |
| `MacPPC7300_OC_20261113.rbf` | 100 MHz | 4 | 714002d | -7.383 ns | `a6b90e2d444f148d5cda18d558881409a9ccc2e9` |

A seed belongs to its source: after any change, the same seed gives another layout. The build date is compiled in too,
so a rebuild on another day may differ from the release file. `docs/MacPPC7300_benchmarks.md` has the scores and the
other 100 MHz seeds tried.

The Verilator benches are in `verilator/`: the CPU (`run.py`, `run_core.py`), the whole machine (`run_machine.py`,
`run_gui.py`), Cuda (`run_cuda.py`), the Memory option (`run_ram.py`), SCSI, CD-ROM and floppy (`run_scsi.py`),
serial (`run_escc.py`) and Ethernet (`run_enet.py`). Some compare the core with [dingusppc](https://github.com/dingusppc/dingusppc) or
[MAME](https://github.com/mamedev/mame) and need their source code. `run.py` and `run_core.py` also need the results
recorded on a real 604, and `run_machine.py` and `run_gui.py` a ROM; both go in `ppctest/runs/` and are not in this
repository. The start of each script says what it checks.

Notes: `docs/MacPPC7300_stubs.md` (what is simplified or missing), `docs/MacPPC7300_plan.md` (the machine),
`docs/DSPPC604_plan.md` and `docs/fpu_pipe_plan.md` (the CPU), `docs/MacPPC7300_sound.md` (sound). `ppctest/` and
`hwprobe/` make test disks for a real Power Macintosh.

## Credits

- dingusppc, the reference for the machine.
- MAME, for the Cuda firmware dump and the 6805 CPU that Cuda was checked against.
- The MiSTer Macintosh Quadra 800 and Macintosh LC cores, for the CD-ROM, game controller, MIDI and file sharing
  designs.
- Sorgelig, for the SDRAM controller this core's is based on, and the MiSTer framework.

## License

The core's own code is GPL v2 or later (`LICENSE`). The SDRAM controller is adapted from GPL v3 or later code, and some
files of the MiSTer framework (`sys/`) are GPL v3 or later. Apple's Cuda firmware, in
`rtl/machine/MacPPC7300_cudarom.sv`, is not covered by these licenses. Apple's ROM is not part of this repository.
