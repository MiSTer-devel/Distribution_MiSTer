# COSMAC VIP for MiSTer

FPGA implementation of the 1977 RCA COSMAC VIP

- CDP1802 CPU, CDP1861 video, hex keypad and beeper
- CHIP-8, CHIP-8X, SUPER-CHIP and native VIP programs
- 2K to 32K RAM
- Color, sound, keypad and ASCII keyboard expansion boards
- Tape playback from .tap files or a cassette player
- J-VIP / VIP-S ROMs, printer capture and a COSMAC Elf front panel

## Installing

- Core: latest .rbf from [releases](releases) in /media/fat/_Computer
- ROMs and software: /media/fat/games/COSMAC-VIP

| ROM | Contents | Bytes | MD5 |
| --- | --- | ---: | --- |
| boot0.rom | VIP monitor | 512 | ACAA27327D868FDED325F212EE97850A |
| boot1.rom | CHIP-8 interpreter | 512 | 0590CECD0FE4FB3BA50E20762B70BAA6 |
| boot2.rom | CHIP-8X interpreter | 768 | 1700849A3E2C06D5FC816EBD011CE579 |
| boot3.rom | Emma 02's VIP super-chip.bin | 2,048 | 48072E406C9A40057F220EBC00A72C46 |

boot0.rom is the system ROM. The others are needed only for their own file types.

## Loading software

| OSD action | File | Notes |
| --- | --- | --- |
| Load CHIP-8 | .ch8 | Needs boot1.rom |
| Load CHIP-8X | .c8x | Needs boot2.rom |
| Load SUPER-CHIP | .sc8, .ch8 | Needs boot3.rom; set RAM to 32K first and press hex A at the startup screen |
| Load Binary | .bin | Loads at 0000 and runs |
| Load ROM (8000-FFFF) | .rom, .bin | Replaces the monitor; see [ROMs and J-VIP](docs/BOOT.md#loading-a-rom) |
| Tape > Load Tape | .tap | See [tape playback](docs/TAPE.md) |

## Expansion boards

| System option | Hardware |
| --- | --- |
| RAM | VP-570 memory boards |
| Keyboard | Two hex keypads (VP-580), or a VP-601/611 ASCII keyboard |
| Elf panel | COSMAC Elf switches and hex displays |
| Color | VP-590 color board |
| Sound | VP-595 or VIP Supersound, with optional second card and PAiA drums |

Color and Sound default to Auto, which fits the boards CHIP-8X expects. See [expansion boards](docs/BOARDS.md).

## Controls

```text
Keypad 1     Keypad 2     VIP
1 2 3 4      7 8 9 0      1 2 3 C
Q W E R      U I O P      4 5 6 D
A S D F      J K L ;      7 8 9 E
Z X C V      M , . /      A 0 B F
```

- F3: RUN switch; hold for RESET, release for RUN
- C held during reset enters the monitor; see [boot keys](docs/BOOT.md)
- Joysticks 1 and 2 drive keypads 1 and 2

| Joystick | Up / Down / Left / Right | Diagonals | Fire | Extra |
| --- | --- | --- | --- | --- |
| 8-way | 2 / 8 / 4 / 6 | 1 3 7 9 | 5 | 0 |
| CHIP-8 | 5 / 8 / 7 / 9 | - | 6 | 4 |

The CHIP-8 profile uses the most common layout in the [CHIP-8 database](https://github.com/chip-8/chip-8-database). Use the keyboard for games with other layouts.

## Video

- Aspect ratio > Original: about 1.49:1 with borders and 1.74:1 without
- Vertical crop: 216p for 5x integer scaling at 1080p (optional offset)
- B/W palette: White, Amber, Green or Inverted

## Guides

- [Expansion boards](docs/BOARDS.md)
- [Tape playback](docs/TAPE.md)
- [Printer capture](docs/PRINTER.md)
- [Booting, ROMs and J-VIP](docs/BOOT.md)
- [Tools](tools/README.md)

## Credits

- J-VIP ROM socket and reset latch: Josh Bensadon and Walter Miraglia (2015), as documented in Costas Skordis's [VIP-S Computer](https://github.com/cskordis/VIP-S-Computer)
- Framework: [MiSTer-devel](https://github.com/MiSTer-devel/Template_MiSTer)

## License

[GPL-2.0](LICENSE)
