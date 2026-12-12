# [Magnavox Odyssey2/Videopac](https://en.wikipedia.org/wiki/Magnavox_Odyssey_2) for [MiSTer Platform](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

### An FPGA recreation of the Odyssey2 and Philips Videopac+ family, rewritten in SystemVerilog from datasheets, schematics and service manuals by [Kitrinx](https://github.com/Kitrinx).

## Features

* Six consoles: Magnavox Odyssey2, Philips Videopac G7000, Videopac C52, Videopac+ G7400, Jopac JO7400, and Odyssey3.
* **Auto** system: picks the console and The Voice setting from the cartridge's CRC with a selectable fallback for unknown carts.
* Cartridges up to 16 KB: standard, XROM, Rally bank latch, 3K banks and the test carts, detected automatically or chosen in the OSD.
* **The Voice** speech module (Auto, Off, On), including Sid the Spellbinder's own speech ROM.
* **C7010** chess module.
* **C7420** home computer module (Videopac+ consoles), with 16 or 32 KB RAM and tape load and save through a mounted BAS or WAV image.
* Full keyboard for each console, and joystick buttons for RESET and keys 0-9.
* Loadable **VDC charset** for custom ROMs. See the [manual](https://github.com/RW-FPGA-devel-Team/Videopac-G7000/tree/main/doc/Charset%20Edit) and some [custom roms](https://github.com/RW-FPGA-devel-Team/Videopac-G7000/tree/main/custom_roms).
* G7200 black and white monitor mode with seven contrast settings.
* **Numstick**: the first pad's analog sticks press keys from an on-screen popup; hold the right stick toward 1-9 or the left stick toward * (CLEAR), 0 or # (ENTER) for a second.
* Savestates.

## Installation

Copy the *.rbf file to `_Console` on your SD card and put cartridge images (\*.BIN) in `games/Odyssey2`. A `boot.rom` in that folder loads as the start-up cartridge.

* **Load Cartridge** loads a \*.BIN, or a \*.ROM on the XROM board (Musician, 4 in 1 Row); those two are also detected from a \*.BIN.
* **Change VDC Font** loads a 512-byte \*.CHR charset.
* For the C7420, choose a Videopac+ console, load the module's cartridge (or set Board to C7420 Computer), and mount a tape image. CSAVE writes back into a BAS image; WAV images are read only.
* Savestates: F1-F4 load slots 1-4 and Alt-F1 to Alt-F4 save them; or hold the Savestates button and press left/right for the slot, up to load, down to save.

Most games show "SELECT GAME" first; press 0-9 on the keyboard or a mapped button. The manuals at [videopac.ch](https://videopac.ch/) list the game options. Which joystick is player 1 changes from game to game; use **Swap Joysticks** if needed.

## Known Issues

* C7010 on the G7000: the board labels can flip to White's view mid-game.
* Odyssey3: Videopac+ graphics may sit slightly right of the 8244 graphics (black side margins in Killer Bees+). I'm not actually sure if this is correct or not.
