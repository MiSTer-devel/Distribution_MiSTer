# [NEC PC8801](https://en.wikipedia.org/wiki/PC88) for [MiSTer Platform](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

This is the port of the [PC8801 MKII SR](http://fpga8801.seesaa.net/category/21233167-1.html) core by Puu-san.

- Thanks to Puu-san for the core
- Thanks to Yosinda
- Thanks for the help of Alanswx and Kitrinx
- Thanks to Sorgelig

## Features
* Modes N, N88V1L, N88V1H, N88V2
* CPU Speeds (4MHz and 8MHz)
* 2 Floppy Drives using D88 format (Disk types supported 2D and 2HD)
* D88 files that hold more than one disk: selecting one on the OSD lists its disks to choose from (Main_MiSTer unstable builds from 2026-10-30)
* Sound chips YM2203 and YM2608 (Sound Board II) with ADPCM, selected with the Sound Board option
* Beeper, including the extended beep (port 40h bit 7) that CMD SING and some early games use for music
* Mouse support (Changed between Mouse and Joypad on the OSD)
* Tape (CMT): loading from .t88 and .cmt images or from the ADC of the analog I/O board, and saving to .t88 images

## Installation
Copy the PC88_\*.rbf file to the root of the SD card. Create a **PC8801** folder on the root/games of the card, and place PC8801 floppies (\*.D88) inside this folder. 
- boot.rom = PC8801 MKII SR BIOS file.  Required to start the core, unless a BIOS ROM is chosen in the OSD (see BIOS ROM below).

## How to build the boot.rom

- 00000 ~ N88BASIC (32ko) mk2sr_n88.rom A0FC0473
- 08000- N-BASIC (32ko) mk2sr_n80.rom 27E1857D
- 10000 ~ N88 4th-0 (8ko) mk2sr_n88_0.rom 710A63EC
- 12000 ~ N88 4th-1 (8ko) n88_1.rom C0BD2AA6
- 14000 ~ N88 4th-2 (8ko) n88_2.rom AF2B6EFA
- 16000 ~ N88 4th-3 (8ko) n88_3.rom 7713C519
- 18000 ~ FONT (8x8) (2ko) + (2ko blank) font.rom 56653188 (not used by the core, which draws the text with the 8x8 font of KANJI1)
- 19000- Simple graphics font (attached Font / graphfont.bin) (4ko) graphfont.bin CDD1BE6B
- 1a000 ~ DISK ROM (8ko) + (16ko blank) mh_disk.rom A222ECF0
- 20000 ~ KANJI1 (128ko) kanji1.rom 6178BD43
- 40000 ~ KANJI2 (128ko) kanji2.rom 154803CC

copy /b mk2sr_n88.rom+mk2sr_n80.rom+mk2sr_n88_0.rom+n88_1.rom+n88_2.rom+n88_3.rom+font.rom+2KO_BLANK_00.ROM+graphfont.bin+mh_disk.rom+8KO_BLANK_00.ROM+8KO_BLANK_00.ROM+kanji1.rom+kanji2.rom boot.rom

The resulting boot.rom is 393216 bytes, CRC32 7E4F92C3 (MD5 9f3ec09d19a0768f01fdbf2826ed3253).

There are several revisions of the N88 4th-0 ROM. Use the one listed above (710A63EC): with 61984BAB, some software does not run correctly (#35, #72).

## BIOS ROM (optional)

A file with the same layout as boot.rom can be chosen in the OSD under Hardware > BIOS ROM, for example to switch between the ROMs of several models. It is used instead of boot.rom, which is then not needed. The OSD remembers the file and the core loads it at every start; a file chosen while the core runs is used from the next time the core is loaded. Press Backspace in the file list to clear the choice; boot.rom is used again from the next time the core is loaded. The OSD does not list files named boot.rom or boot0.rom to boot9.rom, so give the file another name ending in .rom. If the remembered file is moved or renamed, the core does not start: choose the file again in the OSD, or, when the OSD is not shown (VGA without the scaler, or Direct Video), delete config/PC8801.f0, put boot.rom in place and load the core again.

## Dictionary ROM (optional)

The dictionary ROM of the PC-8801MA (ports F0h and F1h) can be chosen in the OSD under Hardware > Dictionary ROM (for example JISYO.ROM). The file must be exactly 512KB; other sizes are ignored. The OSD remembers the file and the core loads it at every start; a file chosen while the core runs is used from the next time the core is loaded. F1h = 00h shows the 16KB bank set in F0h at C000h-FFFFh for reads, as on a MA (F0h values with any of bits 5-7 set select bank 0). Without the file, F0h and F1h do nothing, as on models without the dictionary.

To dump the dictionary ROM of your own PC-8801MA, MA2 or MC, start N88-BASIC V2 with Disk BASIC, put a blank formatted 2D disk in drive 2, run this program and enter 1. Then do the same with a second blank disk and enter 2. Each run writes a 256KB file, JISYO1 or JISYO2, and takes about 10 minutes. Copy both files to a PC and join them with `copy /b JISYO1+JISYO2 JISYO.ROM`.

```
10 CLEAR 300,&HAFFF:INPUT "DISK (1 OR 2)";N:OPEN "2:JISYO"+MID$(STR$(N),2) AS #1:FIELD #1,128 AS D$,128 AS E$
20 A=VARPTR(D$):A=PEEK(A+1)+256*PEEK(A+2):H=INT(A/256)
30 FOR I=0 TO 24:READ D:POKE &HB000+I,D:NEXT:POKE &HB00C,A-H*256:POKE &HB00D,H:DEF USR0=&HB000
40 FOR R=0 TO 1023:B=(N-1)*16+R\64:POKE &HB001,B:POKE &HB00A,192+(R MOD 64):X=USR0(0):PUT #1,R+1:NEXT:CLOSE
50 DATA 62,0,243,211,240,175,211,241,33,0,192,17,0,0,1,0,1,237,176,62,1,211,241,251,201
```

The dumps from my machines are CRC32 A6108F4D (MA), 856459AF (MA2) and BD6EB062 (MC).

## Special key assignments are as follows:

### (PC88->PS/2)
- STOP -> End
- CLR -> Home
- HELP -> F11
- GRPH -> Alt
- COPY -> Print Screen
- PC -> Scroll Lock or Menu
- KANA -> Katakana/Hiragana (each press toggles kana; the Scroll Lock LED shows the state)
- ROLL UP -> Page Up
- ROLL DOWN -> Page Down
- INS/DEL -> Backspace
- INS -> Insert
- DEL -> Delete
- f.6 to f.10 -> F6 to F10
- Full-width (zenkaku) -> Hankaku/Zenkaku (the grave accent key on a US keyboard)
- Conversion (henkan) -> Henkan
- Decision (kettei) -> Muhenkan
- = on the numeric keypad -> Num Lock

Conversion and Decision need a Japanese keyboard, and so does KANA with the JP layout (with the US layout, Right Alt is KANA). With the JP layout, the yen key and the _ key (ro) do too, as a US keyboard has no keys for them.

### Keyboard layout

The OSD option Keyboard layout sets how the PC keyboard maps to the PC-8801.

- JP (default): by key position, for Japanese keyboards. This is the table above.
- US: the symbol keys give the characters on US keycaps. \ gives ¥ and Shift+- gives _. ` has no PC-8801 key and gives nothing, so Full-width is not on the keyboard. For @, ^, :, = and ', the core changes the PC-8801 SHIFT while the key is held, so other keys typed while it is held, or just after a short tap, can get the wrong SHIFT, and the function key labels switch while it is held. Right Alt is KANA (each press toggles kana; the Scroll Lock LED shows the state) and Left Alt is GRPH. With kana or GRPH on when a key is pressed, the key keeps its position.

### FH/MA keyboard on the SNAC

A PC-8801 FH/MA keyboard (the one with the 5-pin mini DIN plug) can be used with SNAC set to Keyboard on the OSD. Its data line goes to D+ of the user port through a 5V to 3.3V level shifter, and the keyboard takes +5V and GND from the port. It works with the common SNAC level converter board: data to D+, +5V to 5V and GND to GND on its 5V side, with its jumper installed. The PS/2 keyboard still works with SNAC set to Keyboard. With SNAC set to Off, the keyboard can stay connected and its keys are ignored.

## Sound Board

The Sound Board option on the OSD selects the sound chips.

- Normal(SR) (default): the YM2203 at 44h-45h only, as a PC-8801 mkII SR without a sound board.
- OnBoard(FA/MA+): a YM2608 at 44h-47h, as on the FA, MA and later models. N88-BASIC reads as version 1.9, as on the MA, for software that picks the sound ports from the version.
- Add-on (SB2): the YM2203 at 44h-45h and Sound Board II (YM2608) at A8h-ADh, as an SR with the board fitted. This was the default before.

Some software only supports one of these. You could find more information on this issue ticket https://github.com/MiSTer-devel/PC88_MiSTer/issues/11.

The YM2608 can put each FM sound on the left, the right or both channels. The Stereo Mix option on the OSD mixes some of each channel into the other (None, 25%, 50%, or 100% for mono). With Normal(SR) the sound is already mono.

## Write-Protection of D88 files

The D88 format has a status to know if the file is write protected or not. The core checks this status and not write on D88 file if protected.
You could check and change the write protection of D88 file using this application https://moochos.nobody.jp/en/software/d88edit/index.html.

## Tape (CMT) input

A tape image (\*.t88 or \*.cmt) is selected with Tape on the OSD, from the **PC8801** folder.
Load as usual, with `CLOAD` in N-BASIC or `LOAD"CAS1:"` in N88-BASIC. The image plays while
the program runs the cassette motor and stops with it, at 600 or 1200 baud as the program sets.
It goes on from where it stopped; a reset, or selecting the image again, starts it from the
beginning. A .t88 image keeps the pauses between blocks; a .cmt image has none, so some programs
need the .t88. Unmounting the image (Backspace in the file list) returns to the ADC input.

Without an image, a tape can be loaded by playing it into the ADC input of the analog I/O
board. Connect the recorder's line or earphone output to that input, start the tape and load
as usual. Both tape speeds (600 and 1200 baud) work. The motor is not controlled, so the tape
has to be started by hand.

Saving goes to a .t88 image, which has to exist beforehand because the core cannot create
files. An empty one can be made with, for example:

    printf 'PC-8801 Tape Image(T88)\0\1\0\2\0\0\1\0\0\0\0' > rec.t88 && truncate -s 256K rec.t88

256 KB holds about 40 minutes at 1200 baud. Select the image with Tape, set Tape Record to On
and save as usual (`CSAVE"name"` in N-BASIC, `SAVE"CAS1:"` in N88-BASIC). Recording starts at
the beginning of the image, and everything saved until Tape Record is set to Off follows on, as
on a real tape. To load it back, set Tape Record to Off, wait for "Tape: saved" on the OSD,
select the image again and load as usual. After a reset, select the image again before
recording. When recording cannot start or has to stop (a read-only or .cmt image, an image that
is too small or full), the OSD says why.

## Video timing

The Video timing option on the OSD selects the monitor the core runs with. It takes effect
at the next reset.

- 31kHz (default): 640x400, the timing the core has always used.
- 24kHz: 640x400 at 24.8kHz and 55.4Hz, as a PC-8801 with a high-resolution monitor.
- 15kHz: 640x200 at 15.98kHz and 62.4Hz, as a PC-8801 with a standard monitor. Software that
  selects the 400-line mode shows the 200-line monochrome screen, as on the real machine.

With 24kHz and 15kHz, port 40h, the frame rate and the text follow the real machine, and the
text uses the 8x8 font of KANJI1 (21000h in boot.rom). The VGA output is the raw signal unless
the scaler is enabled in MiSTer.ini (`vga_scaler=1` or `vga_fb=1`), so a VGA monitor that only
takes 31kHz needs `vga_scaler=1` and a `video_mode` the monitor accepts.
On HDMI, Scale set to V-Integer keeps the lines the same thickness.

## Color levels

The Color levels option on the OSD sets the brightness of the 8 levels of each color.

- Linear (default): even steps from black to full, as the core has always done.
- Real PC-88: the levels measured on a real PC-8801FH. Level 0 is black and levels 1 to 7 rise
  in even steps from about 30% of full, so dark colors are brighter than with Linear.

Gamma correction is applied after this, with either setting.

## TODO
- Add support of other models like PC8801MC
- ...
