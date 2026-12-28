# [Nokia N-Gage](https://en.wikipedia.org/wiki/N-Gage) for MiSTer

The core runs N-Gage games and Symbian OS 6.1 applications using
Nokia's original firmware.

## Features

- Original N-Gage (NEM-4) or N-Gage QD (RH-29), detected automatically
  from the firmware
- Support for J2ME games using MIDP 1.0
- [ARM925T processor](docs/CPU.md) at 104 MHz, 16 MiB of RAM and
  24 MiB of NOR flash
- 176 × 208 color display, upright or rotated 90° in either direction
- 16-bit mono sound at 8 or 16 kHz
- The phone's full keypad, soft keys and rocker on a [keyboard or gamepad](#controls)
- Writable [game cards](#game-cards) for one or more games
- Automatic saves for the C: drive and phone settings
- [Launchers](docs/FIRMWARE-PROFILES.md#using-more-than-one-firmware)
  with separate saves for each firmware version

## Requirements

- MiSTer with at least 64 MB of SDRAM
- Keyboard or gamepad
- `N-GageQD RH-29.zip` (QD 4.10) from the Internet Archive's
  *Nokia DCT4 firmwares* collection ([other firmware](docs/FIRMWARE-PROFILES.md))

## Setup

1. Drop the firmware ZIP into the [firmware unpacker](https://ngage-mister.vercel.app/).
   Save `boot0.rom` and `boot1.rom` in `games/NGage/`.
2. Extract [blank-drives.zip](releases/blank-drives.zip?raw=true)
   into the same folder. It contains `boot0.vhd` and `boot1.vhd`.
3. Start the core. Press Enter (X on a gamepad) at the time and date prompts.

## Game cards

Drop a game folder, archive (ZIP, RAR or 7z), J2ME `.jar` or Aaru dump into the
[card maker](https://ngage-mister.vercel.app/cards). Save the `.mmc`
image in `games/NGage/`. Several games can share a card up to 2 GB.
If a game asks for its own card, make a separate image.

Choose **Mount MMC card**. If the game doesn't start, press Home (Start
on a gamepad) to open the phone's menu. For Java games, open **Extras → Apps**
and select the game with Enter (X on a gamepad).
Exit the game before changing cards. MiSTer remembers the last card you mounted.

The QD loads [FixQD by zg](web/fixqd/) from C: at startup. It stops
background scans that can interrupt play on large cards.

## Saves

**Back up and restore both VHD files together.** The original N-Gage's
fresh settings file tells the phone to format C: on first boot, even if
it already contains saves.

If you just saved a game, choose **Save C: and PMM now** and wait for
confirmation before powering off.

## Controls

| Phone key | Keyboard | Gamepad |
| --- | --- | --- |
| Rocker | Arrow keys | D-pad |
| 5, 7 | Z, X | A, B |
| OK | Enter or Space | X |
| Left and right soft keys | `[`, `]` | L, R |
| Menu | Home | Start |
| Call | A | Select |
| End | S | |
| 0 | 0 or keypad 0 | Y |
| 1–9 | Number row or keypad | |
| `*` | Keypad `*` or keypad `-` | |
| `#` | Backtick (left of 1), `=` or keypad `/` | |
| Clear | Backspace or Delete | |
| Edit | Left Shift | |
| Power | P | |

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Black screen or invalid firmware | Check the [ROM names and sizes](docs/FIRMWARE-PROFILES.md). Use a matching pair. |
| “Memory card corrupted” after a game starts | Drop the single-game `.mmc` back into the [card maker](https://ngage-mister.vercel.app/cards). It can restore [known card IDs](docs/CARD-IDS.md). Rebuild shared cards from the original files. |
| “Applications: System error” in Extras → Apps | [Rebuild the Java card](https://ngage-mister.vercel.app/cards) from the original JARs. Keep the old image as a backup because rebuilding does not transfer saves. |
| Nokia logo for over five minutes on first boot | Check that [`boot0.vhd` (4 MiB) and `boot1.vhd` (64 KiB)](docs/FIRMWARE-PROFILES.md#file-slots) are writable. |
| Slow boot after a power cut | Let the phone finish repairing C:. |
| Clock on a black screen | Press any key to dismiss the screen saver. |
| Sonic N shows a muted speaker | Press 0 (Y) a few times to raise the volume. |

Bluetooth multiplayer is unavailable. The QD can search for devices,
but the core has no radio.

[Known issues](docs/TODO.md) ·
[RetroTINK 4K profile](docs/RETROTINK4K.md) ·
[Building and testing](docs/BUILDING.md)

## Credits

- [**alanswx**](https://github.com/MiSTer-devel/EXL100_MiSTer/commits?author=alanswx)
  for assistance with core development.
- **Revanth Kamaraj** for [ZAP](https://github.com/krevanth/ZAP), the basis
  of the [ARM925T's caches and MMU](rtl/cpu/NOTICE).
- **Sorgelig** for the [MiSTer framework](sys/) and [SDRAM controller](rtl/mem/sdram.sv).
- **zg** for [FixQD](web/fixqd/).

AI tools assisted with firmware analysis, flash descrambling and Verilog development.

## License

The [CPU](rtl/cpu/) includes code from Revanth Kamaraj's ZAP processor
([NOTICE](rtl/cpu/NOTICE), [GPL-3.0-or-later](rtl/cpu/LICENSE)).
The rest of the project's own code is [GPL-2.0-or-later](LICENSE).
The combined core is distributed under GPLv3.
