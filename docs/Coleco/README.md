# [ColecoVision](https://en.wikipedia.org/wiki/ColecoVision) and [Sega SG-1000](https://en.wikipedia.org/wiki/SG-1000) for [MiSTer Platform](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

## General description

The ColecoVision is an 8-bit home video game console released by Coleco in 1982, built around a
Zilog Z80 CPU and a Texas Instruments TMS9928A video chip. It became known for near-arcade-accurate
ports of contemporary coin-op titles (Donkey Kong, Zaxxon, Turbo) and for its 12-key numeric keypad
controller, which many games used at start-up to select difficulty or game variant.

This core also supports the **Sega SG-1000**, Sega's first console, which shares closely related
hardware (same CPU/video family) and is emulated here as an alternate mode rather than a separate
core.

The ColecoVision could also be expanded with the **Super Game Module (SGM)**, which added extra RAM
and improved sound. Some software in this core's library targets that expanded hardware; the "RAM
Size" option below controls this.

## Installation
* Copy the *.rbf file to the /_Console directory of the system SD card.
* Place ROMs into the /games/Coleco folder.

## Supported Filetypes
* `.col` / `.bin` / `.rom` files for the Coleco system
* `.sg` files for the SG-1000 system

## Controls

The ColecoVision hand controller has a 4-directional disc, two side fire buttons, and a
12-button keypad (0-9, `*`, `#`). The Super Action Controller variant adds a spinner and two extra
buttons ("Purple Tr" and "Blue Tr"), which this core also exposes for compatibility.

A standard gamepad covers the D-pad and both fire buttons directly; the keypad is best handled via
the keyboard hybrid described below, since most controllers don't have enough buttons to map all 12
keys comfortably.

| ColecoVision    | MiSTer Suggested    |
|-----------------|---------------------|
| Disc Up         | D-Pad Up            |
| Disc Down       | D-Pad Down          |
| Disc Left       | D-Pad Left          |
| Disc Right      | D-Pad Right         |
| Fire 1          | A / South           |
| Fire 2          | B / East            |
| 0-9, *, #       | (keyboard or remap) |
| Purple Tr (SAC) | (remap as needed)   |
| Blue Tr (SAC)   | (remap as needed)   |

Gamepad remapping is available in the MiSTer menu under "Define Coleco buttons."

### Keyboard Keypad Mapping

Most ColecoVision games only need the keypad briefly, to pick a skill level or start the game, but a
few, such as War Games, use it during actual play. Keyboard keys are mapped directly to the
controller keypad via scancode, so a standard gamepad without a keypad can still play the full
library.

| Keypad | P1 Keyboard | P2 Keyboard |
|--------|-------------|-------------|
| 0      | X           | .           |
| 1      | 1           | 8           |
| 2      | 2           | 9           |
| 3      | 3           | 0           |
| 4      | Q           | I           |
| 5      | W           | O           |
| 6      | E           | P           |
| 7      | A           | K           |
| 8      | S           | L           |
| 9      | D           | ;           |
| *      | Z           | ,           |
| #      | C           | /           |

P1 and P2 use entirely separate physical keys, so both keypads can be used at once on a single
keyboard without conflict. Advanced users may wish to use a standalone numeric keypad, using the
Button/Key remap option if a change to the mapping is desired.

## Options

| Option         | Description                                                                                                |
|----------------|------------------------------------------------------------------------------------------------------------|
| Joysticks swap | Swaps player 1 and player 2 controller inputs.                                                             |
| RAM Size       | 1KB (stock ColecoVision), 8KB, or SGM (Super Game Module). Set this to match what the loaded game expects. |

## Save states (8 slots)

You can freeze the game exactly where it is and pick it up later, at eight
different points. It works for SG-1000 games as well as ColecoVision ones.

**Setting it up, once per game:**

1. Put an empty state file in your `Coleco` folder, named after the game - for
   example `Zaxxon.sst`. It is simply **512 KB of nothing**: the eight slots sit
   side by side inside it, so it has to be that size from the start because the
   last slot lives at the end of it. Any of these makes one:

   * on the MiSTer itself, from a terminal or over SSH:
     `dd if=/dev/zero of=/media/fat/games/Coleco/Zaxxon.sst bs=1K count=512`
   * on Windows: `fsutil file createnew Zaxxon.sst 524288`
   * on Linux or macOS: `truncate -s 512K Zaxxon.sst`

   `Coleco_savestates.sst` in this repository is exactly that file, ready to
   copy and rename if you would rather not use a command line.

   **Use one file per game**, and you get **eight slots for that game**. A
   state does not contain the cartridge, only the machine, so a file is only
   useful with the game its states were taken on - and one file each is what
   keeps all eight slots available to every game.
2. Start the game, open the OSD and choose **Savestate file**, then pick that
   `.sst`. It stays mounted until you pick another one. A brand new file is all
   empty slots, and an empty slot simply refuses to load.

**From the keyboard - one key per slot, no menu needed:**

| | |
|---|---|
| **F1 ... F8** | load the state from slot 1 ... 8 |
| **Shift+F1 ... Shift+F8** | save the state into slot 1 ... 8 |

The function key carries the slot number, so all eight states are one key press
away each.

> **Shift, not Alt.** The MiSTer firmware keeps `Alt+Fn` and `Ctrl+Fn` for
> itself and hands the core the bare function key, so those two combinations
> arrive as an ordinary load. This was measured on the hardware, not guessed.

**From a pad, all eight slots too.** Map **Savestates** - the last entry in the
controller mapping list - to a spare button, then hold it down:

| | |
|---|---|
| **LEFT / RIGHT** | pick the slot, 1 to 8 |
| **DOWN** | save into it |
| **UP** | load from it |

While that button is held the console sees nothing at all from that pad, so you
cannot nudge the game while picking a slot. Hold it on its own for a moment and
the controls are spelled out on screen.

**You are told what happened.** Every save, load and slot change prints a line
on screen - *Saved to slot 3*, *Loaded slot 3*, *Slot 4* - so eight slots do not
have to be kept in your head. The **Savestate slot** entry in the menu follows
along, and setting it there works too.

Nothing fires while the OSD is open, so browsing the menu cannot save or load by
accident.

The picture holds still for a moment while the state is written or read, and the
user LED lights up - that is the machine standing still, not a crash.

**Things worth knowing:**

* Each slot carries a signature of the cartridge it was taken on, and the
  system it was running as. Load a state from a different game and it is
  refused after the very first block, with the running game left completely
  untouched - not one byte of it is written.
* Because the check is per slot and not per file, a file shared between two
  games does work: each slot simply refuses to load unless its own game is
  running. It is still the wrong way round - you lose slots and have to
  remember which slot belongs to what - which is why one file per game is the
  arrangement to use.
* Sound may click once when a state is loaded, and the top line of sprites can
  be drawn one scanline late. Both are gone within a frame.

## Changelog 20261129

- Added keyboard-to-keypad hybrid input for players 1 and 2 (12-key numeric keypad via `ps2_key`
  scancode decode, OR'd into the existing joystick-based keypad input so real keypad-adapter
  controllers are unaffected)

## Credits

Original core https://github.com/wsoltys/mist-cores/tree/master/fpga_colecovision

ColecoVision port to MiSTer by Sorgelig.

Save state support was designed, written and bench tested with
[Claude Code](https://claude.com/claude-code), Anthropic's AI coding agent,
working from the existing core - the T80 CPU snapshot ports Sorgelig had already
built into the CPU are what made it a small job. It was verified in simulation
(a state is saved on one run and restored on another, and the two machines then
execute identically, byte for byte) and compiled with Quartus 17.0.2.
