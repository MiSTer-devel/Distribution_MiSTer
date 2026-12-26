# Macintosh Plus for the [MiSTer Board](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

This is a port of the [Plus Too core](https://github.com/mist-devel/mist-binaries/tree/master/cores/plus_too) from MiST which is the port of the [Plus Too project](http://www.bigmessowires.com/plus-too/).

I've tried to optimize the code by converting to synchronous style and fixing some glitches and instabilities.

## Usage

* Copy the [*.rbf](https://github.com/MiSTer-devel/MacPlus_MiSTer/tree/master/releases) onto the root of SD card
* Copy [boot0.rom & boot1.rom](https://github.com/MiSTer-devel/MacPlus_MiSTer/tree/master/releases) (Plus and SE ROM files) to MacPlus folder
* To use the 128K or 512K models, also copy [boot2.rom](https://github.com/MiSTer-devel/MacPlus_MiSTer/tree/master/releases) (64K ROM file) to MacPlus folder
* To use the SE FDHD, also copy [boot3.rom](https://github.com/MiSTer-devel/MacPlus_MiSTer/tree/master/releases) (SE FDHD ROM file) to MacPlus folder
* Copy disk images in raw, Disk Copy 4.2 or MOOF format to the MacPlus folder. A System 6.0.5 boot disk, [Disk605.dsk](media/Disk605.dsk), is in the media folder

After a few seconds, the floppy disk icon should appear. Open the on-screen display using the F12 key and select a disk image. If a bootable system is found on disk, a smiling Mac icon will appear. MacPlus will then begin booting into the desktop.

## Models

The "Model" entry in the on-screen display selects the machine (Plus by default). The selection takes effect on "Apply and reset"; until then the menu shows "Changes pending".

| Model | ROM file | ROM | RAM | Floppy drive | SCSI |
| --- | --- | --- | --- | --- | --- |
| 128K | boot2.rom | 64K | 128K | 400K single-sided | no |
| 512K | boot2.rom | 64K | 512K | 400K single-sided | no |
| 512Ke | boot0.rom | 128K | 512K | 800K double-sided | no |
| Plus | boot0.rom | 128K | 1MB or 4MB | 800K double-sided | yes |
| SE | boot1.rom | 256K | 1MB or 4MB | 800K double-sided | yes |
| SE FDHD | boot3.rom | 256K | 1MB or 4MB | 1.44MB SuperDrive | yes |

ROMs are identified by the checksum in their first four bytes:

| ROM file | ROM | Checksum |
| --- | --- | --- |
| boot0.rom | Macintosh Plus (v3) | 4D1F8172 |
| boot1.rom | Macintosh SE | B2E362A8 |
| boot2.rom | Macintosh 512K | 28BA4E50 |
| boot3.rom | Macintosh SE FDHD | B306E171 |

Model notes:
- "Memory" option only applies to models with upgradeable RAM: Plus, SE and SE FDHD
- SCSI, CD-ROM and CD Volume entries are grayed out for models lacking a SCSI bus
- The 128K and 512K have a single-sided drive and a ROM that predates HFS, so disks must be 400K MFS images

## Alternate ROMs

"Load ROM" under Advanced resets the selected model with the chosen ROM or BIN file. Changing models reverts the override. 128K, 512K, 512Ke, and Plus accept 64 KiB or 128 KiB images (and complete 1 MiB ROM-inator images). The SE and SE FDHD accept 256 KiB images only. An incompatible override leaves the stock slot selected.

For split EPROM dumps, interleave high then low bytes. The ROM-inator maps read-only at `$400000–$4FFFFF`. A ROM swap leaves RAM, drives and SCSI hardware unchanged.

## Floppy disk support

Internal and external floppy disk drives are both supported. They are the "Internal floppy" and "External floppy" entries in the OSD.

Floppy disk images may be raw DiskDup images (.dsk) or Disk Copy 4.2 images (.image, .dc42). Raw single-sided 400k images must be exactly 409,600 bytes and double-sided 800k images exactly 819,200 bytes. A Disk Copy 4.2 image is accepted when it has the standard 84-byte header and a 400k or 800k data fork, followed either by no tag fork or by the matching 9,600-byte or 19,200-byte one. The 12 tag bytes of each sector go out on the emulated disk ahead of its 512 data bytes, as on a real floppy, so software that reads the tags sees them. Disk Copy 4.2 images always mount write-protected.

Applesauce MOOF bitstream images (.moof) of 400k and 800k disks play back bit by bit from their recorded tracks. The image's write-protect flag is honored. Writes go back into existing tracks; blank tracks stay blank. FLUX tracks are not supported yet.

The SE FDHD has SuperDrives, which also read and write MFM disks: raw 720k (737,280 bytes) and 1.44 MB (1,474,560 bytes) images, Disk Copy 4.2 images of either, and 1.44 MB MOOF images. Its second floppy slot is set by "FDHD Floppy 2" under Advanced, taking effect on "Apply and reset": External (a SuperDrive on the external port), Internal (a second SuperDrive in the upper internal bay), or Internal (800K) (an 800k drive in that bay, which reads GCR disks only).

Floppy disk images are writable when "Floppy Write" is set to On (the default is Off). An image marked read-only on the SD card stays write-protected. Disks can be erased and reformatted from the Mac (Special > Erase Disk), One-Sided or Two-Sided; an 800k image erased One-Sided becomes a 400k volume.

Floppy disk images cannot be loaded while the Mac accesses a floppy disk. Thus, it's recommended to wait for the desktop to appear until a second floppy can be inserted. Before loading a different disk image, it's recommended to eject the previously inserted disk image from within the OS.

Official system disk images are available from an archived Apple support page [here](https://web.archive.org/web/20141025043714/http://www.info.apple.com/support/oldersoftwarelist.html). Under Linux these can be converted into the desired dsk format using [Linux StuffIt](http://web.archive.org/web/20060205025441/http://www.stuffit.com/downloads/files/stuffit520.611linux-i386.tar.gz), unar, and [dc2dsk](http://www.bigmessowires.com/dc2dsk.c), in that order. A shell script has been provided for convenience at [tools/bin2dsk.sh](tools/bin2dsk.sh).

## Hard disk support

The MacPlus core supports SCSI hard drive images up to 2GB (HFS) in size, with a .vhd or .img extension. The core currently implements only a subset of the SCSI commands. This is sufficient to read and write the disk, to boot from it, and to format it using the setup tools that come with System 6.0.8.

Two SCSI hard disks are supported, at SCSI IDs 6 and 5. The images to be used are selected from the "HDD (SCSI ID 6)" and "HDD (SCSI ID 5)" entries in the on-screen display (.img or .vhd). Copy the boot.vhd to MacPlus folder and it will be automatically mounted at start. The format of the disk image is the same as the one used by the SCSI2SD project, documented [here](http://www.codesrc.com/mediawiki/index.php?title=HFSFromScratch).

It has been tested that System 6.0.8 can format the SCSI disk, as well as doing a full installation from floppy disk to the harddisk. However, keep in mind the core is an early work in progress and expect data loss when working with HDD images.

A matching harddisk image file is [media/empty_hdd.zip](media/empty_hdd.zip). This is a 20MB harddisk image with correct partitioning information and a basic SCSI driver installed. The data partition itself is empty and unformatted. After booting the Mac will thus ask whether the disk is to be initialized. Saying yes and giving the disk a name will result in a usable file system. You don't need to use the Setup tool to format this disk as it is already formatted, but you can format it if you want to. This has only been tested with System 6.0.8.

A tool to create harddisk images (with working SCSI driver and partition table) is available [here](https://diskjockey.onegeekarmy.eu/).

## Apple HD20 support

An Apple HD20, the hard disk that connects to the external floppy port, is selected from the "HD20" entry and takes the same .img or .vhd images as the SCSI disks. A floppy drive can be daisy-chained behind it, so the internal floppy, the HD20 and the external floppy are all usable at once. Capacity is not limited to the original's 20MB.

A Plus or 512Ke boots from the HD20 directly. A 512K needs Apple's "Hard Disk 20" startup floppy, and a 128K cannot use the drive. With an HD20 mounted, a System without the HD20 driver cannot reach the external floppy, as on real hardware.

## CD-ROM support

A SCSI CD-ROM drive at ID 3 is selected from the "CD-ROM (SCSI ID 3)" entry. ISO, TOAST, CUE/BIN and CHD images are accepted. The Mac cannot boot from CD; System 6 and 7 need Apple's CD-ROM driver installed on a hard disk before a disc will mount. Setting "CD-ROM drive" under Advanced to Disabled removes the drive from the SCSI bus.

Audio tracks play through the core's audio output, mixed with the Mac's own sound, from CUE/BIN or CHD images. "CD Volume" under Audio & Video sets the drive's own output level.

CD-ROM support needs a Main_MiSTer that knows about the MacPlus CD-ROM slot; the change is merged and reaches users with the next MiSTer binary release.

## CPU

The CPU speed can be adjusted to 8 MHz (original speed) or 16 MHz. This port implements a workaround to allow booting from SCSI when using the 16 MHz configuration.

The CPU model can be set to 68000 (the cycle-accurate fx68k), 68010 or 68020 (TG68K, which is not cycle-accurate). Changing the model takes effect on "Apply and reset".

At 8 MHz with the 68000, the core runs at the speed of a real machine: the CPU clock is 7.8336 MHz and bus accesses take the wait states of a real Plus or SE, including video's share of RAM. 16 MHz and the 68010/68020 keep the previous, faster timing.

## Video

The core outputs the Mac's own 512x342 picture at the real 22.25 kHz / 60.15 Hz, and the MiSTer scaler sizes it for the display. Scale (under Audio & Video) set to V-Integer gives a sharp 3x picture on a 1080p display. A VGA monitor that cannot sync to 22 kHz needs `vga_scaler=1` in the `[MacPlus]` section of MiSTer.ini.

## Memory

1MB and 4MB memory configurations are available on the Plus, the SE and the SE FDHD; the other models had their RAM soldered down and always report their own size. Cold boot with 4MB RAM selected takes some time before it starts to boot from FDD/SCSI, so be patient. Warm boot won't take as long.

## Keyboard

The Alt key is mapped to the Mac's Command (⌘) key, and the Windows key is mapped to the Mac's Option (⌥) key. Core emulates keyboard with numeric keypad.

## Mouse

"Mouse Speed" under Advanced sets how many host mouse counts make one Mac mouse count; higher is slower. The default of 8 suits a typical mouse of about 1400 cpi. It applies to the Plus mouse and the SE's ADB mouse alike.

## PRAM

The Mac keeps settings such as the sound volume, the mouse and keyboard settings and the alarm clock in parameter RAM (PRAM). The core models the Plus clock chip with its 256 bytes on every model; the 128K and 512K ROMs use only the first 20 bytes, as on the originals. To keep PRAM across core loads, mount an image with "PRAM image" under Advanced; a default one for every model is included as [releases/MacPlus.nvr](releases/MacPlus.nvr). The core then:

- loads it when the core starts (if the Mac is already running by then, it restarts once to use it)
- saves it a couple of seconds after the Mac last changes PRAM, and whenever the OSD opens
- when you mount a different image while the Mac is running, shows "Changes pending" and switches to the new image at the next reset (the running Mac's settings are not saved into the new file)

"Clear PRAM and reset" under Advanced clears PRAM, and the mounted image with it, then restarts the Mac, which writes its default settings. The Plus ROM has no keyboard shortcut for this, and the original's equivalent was removing the battery.
