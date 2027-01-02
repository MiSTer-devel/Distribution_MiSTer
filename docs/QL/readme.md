# Sinclair QL for [MiSTer Board](https://github.com/MiSTer-devel/Main_MiSTer/wiki) 

This is a much advanced port of the Sinclair QL implementation for the [MiST](https://github.com/mist-devel/mist-board/tree/master/cores/ql)

### Changes from MiST implementation:
* Switched CPU to cycle-perfect fx68 core
* QL/16Mhz/24Mhz/42Mhz CPU speeds
* 896kB/4096kB of RAM
* Support for SMSQ/E operating system using a GoldCard like implementation and boot ROM ("MiSTer Gold Card", also contains TK2). Automatically enabled when 4MB RAM is selected
* Full QL-SD support using real QL-SD card in secondary slot or QL-SD images (often called "QXL.WIN" files) on primary card. Needs QL-SD driver 1.08 or higher
* Allow dynamic mounting of QL-SD images from OSD
* Allow switching OS from the OSD
* RTC

### Installation:
* Copy the *.rbf file to the root of the SD card. 
* Download the MiSTer_QL_OS zip file from https://www.kilgus.net/ql/mister/ and copy one of the files (JS, Minerva English or Minerva German) as boot.rom into QL folder.
* Download qlsd_win_demo.zip from same page and extract it as boot.vhd to QL folder (or QL.vhd in root folder) if it should automatically be mounted. Otherwise mount later using OSD.
* Optionally copy some *.mdv files to QL folder.

## Operating systems
All QL operating systems are supported. More ROMs are available from http://www.dilwyn.me.uk/qlrom/. ROM size should be 49152 for pure OS images or 65536 for OS + 16kB extension ROM. QL-SD can be used if the QL-SD driver is in the extension ROM, but otherwise ROMs like TK2 are supported, too.

Additionally the much enhanced SMSQ/E operating system is now supported. The MiSTer SMSQ/E version is basically a GoldCard SMSQ/E minus the floppy driver as that is not implemented. Download it from https://www.kilgus.net/ql/mister/. It should be put into a QL-SD image and then be executed using LRESPR.

## QL-SD images
The new QL-SD driver uses QLWA type hard drive image files. These are the same files also supported by most major emulators (QPC, QemuLator, SMSQmulator) and native hardware solutions (QL with QL-SD, Q40/Q60, Q68), so data exchange is fairly easy. Images on a secondary SD card must be contiguous or data loss can happen! Best to copy it onto a clean SD card. Images on the primary SD are not affected from this limitation.
When an image is mounted from the primary SD the secondary SD slot remains available as "card 2" and any file called "QXL.WIN" on it is automatically mounted as the "WIN2" device (e.g. "DIR win2_"). Different files can be mounted using the WIN_DRIVE command, see QL-SD manual for details.

## MDV images
Files can be loaded from microdrive images stored in MDV files in QLAY format. These files must be exactly 174930 bytes in size. Examples can be found in http://web.inter.nl.net/hcc/A.Jaw.Venema/psion.zip as well as in the [releases](https://github.com/MiSTer-devel/QL_MiSTer/tree/master/releases) directory.

## Expansion cards
The cards need their ROMs, which are not included. Copy them to the QL folder with these names, or load them from the OSD. They are not available with 4096k of RAM, where the Gold Card is used.

| File | Card | ROM |
|---|---|---|
| boot1.rom | Trump Card | `tc219_bin`, from `tc219.zip` in the [ROM page of Dilwyn Jones](https://www.sinclairql.net/djw/qlrom/index.html) |
| boot3.rom | QSound | `Qsound_V1.94.rom`, from the [QSound clone of Álvaro Alea](https://github.com/alvaroalea/QL_QsoundQprint_clone/tree/main/ROM) |

### Trump Card
* Three 720K floppy drives that can be read, written and formatted. The images have no header (IMG, FLP, DSK), 737280 bytes. `boot1.vhd`, `boot2.vhd` and `boot3.vhd` are mounted automatically.
* `DIR flp1_` shows the files of a disk. With a disk in FLP1 at the start, the card calls the drives `mdv1_`, `mdv2_`...; `FLP_USE flp` changes the names back.
* The card always brings its RAM: 128k becomes 896k. Turn it off in the OSD for software that needs an unexpanded QL.

### QSound
* AY-3-8910 at $C0000, with `BELL`, `EXPLODE`, `SHOOT` and `PLAY` in BASIC. The RAM ends there: 640k with the Trump Card.
* For demos made for an unexpanded QL: JS ROM, 128k of RAM and the Trump Card off.

### OS Card
* 1k of RAM over the vectors of the ROM, for the [CP/M-68K of Álvaro Alea](https://github.com/alvaroalea/QL_CPM68K). Use it with 896k of RAM and the QSound off, and leave it off for everything else.

Changes of the cards work from the next reset. They come from the [core for the MiST family](https://github.com/rwmist-devel/QL_MiST) by Shaeon (Carlos Palmero), who added them with the help of Claude (Anthropic). The Trump Card follows its emulation by Álvaro Alea in [sQLux](https://github.com/alvaroalea/sQLux), and the AY is [JT49](https://github.com/jotego/jt49) by Jose Tejada.
