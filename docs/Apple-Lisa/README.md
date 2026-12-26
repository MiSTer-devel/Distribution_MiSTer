# Apple Lisa for MiSTer

Emulates a Lisa 1 with two Twiggy drives or a Lisa 2/5 with a Sony drive. 

The Macintosh XL Screen Kit (608x431) is enabled when CPU ROM 3A is used. 800K disks are supported with the appropriate driver. Experimental LisaDAC hardware support.

## Usage

* Copy the latest RBF from [/releases](/releases) to a core folder on your SD card (e.g. `/media/fat/_Computer`)
* Place Lisa media in e.g. `/media/fat/games/Apple-Lisa/`

| Machine | I/O ROM | Floppy menu |
| --- | --- | --- |
| Lisa 1 | 40 (Twiggy) | Floppy (Twiggy 1) or Floppy (Twiggy 2) |
| Lisa 2/5 | A8 (Sony) | Floppy (Sony) |

****

**F11** is the soft power key. **Alt** is the Apple key. **F1** and **F2** eject Twiggy disks 1 and 2. The power key and Twiggy eject buttons are software-based and require the Lisa to respond in order to work.

**IMPORTANT: When finished using the core, press F11 and wait for the screen to blank first. Clean shutdown is required on Lisa to avoid corruption and data loss.** Pressing F11 again while shut down will restart the Lisa.

## Guides

- [Disks](docs/DISKS.md) — image formats, blank drives, auto-mounting and checksums
- [Settings](docs/SETTINGS.md) — video, speed, serial ports, ROMs and Macintosh XL
- [Project and credits](docs/PROJECT.md) — hardware, development and licensing

Ported from [alexthecat123’s LisaFPGA](https://github.com/alexthecat123/LisaFPGA). MiSTer port by Alan Steremberg.
