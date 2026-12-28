# Macintosh SE/30, IIcx, IIci and IIsi for the [MiSTer Board](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

Emulation cores for the **Apple Macintosh SE/30**, the **Macintosh IIcx**, the **Macintosh IIci** and the
**Macintosh IIsi** running on MiSTer FPGA. The IIcx is the SE/30's machine in a desktop case, with NuBus slots in
place of the built-in screen; the IIci is the 25 MHz 68030 Macintosh with built-in video, and the
IIsi its 20 MHz relative. All four cores are built from this one source tree.

The cores are built from Apple's documentation (the *Guide to the Macintosh Family Hardware*,
Apple's schematics and chip specifications, and the chips' manuals), with MAME and WinUAE used
as cross-checks. The CPU is the TG68K core with a 68030 PMMU, extended here to the full 68030
bus and caches; the SCSI targets (hard disks and CD-ROM) are a rewrite of the MacPlus core's.
The IIcx's NuBus interface and video card follow Apple's *Designing Cards and Drivers for the
Macintosh Family* and the card's own declaration ROM; the IIci's memory and video follow
Apple's specifications of its MDU and RBV chips.
See [Credits](#credits) for the people whose work this builds on.

## Status

### Working

- Boots **System 6.0.5, 6.0.8, 7.1 and 7.5.5** from floppy or SCSI, in 24-bit or 32-bit mode
  (the IIci is tested with 7.1, 7.5.5 and 7.6.1, the IIsi with 6.0.8 and 7.5.5);
  the SE/30 and IIcx stop at 7.5.5: 7.6 needs a 32-bit clean ROM, and theirs are not
- Runs **A/UX 3.1**, Apple's Unix, with its X11 clients (see [A/UX](#aux))
- Runs **NetBSD 11.1** (mac68k) with its SBC kernels (see [NetBSD](#netbsd))
- **68030 CPU with PMMU and caches**, timed to match a real machine: 15.67 MHz on the SE/30 and
  IIcx; 25 MHz on the IIci and 20 MHz on the IIsi, with burst fills
- **68882 FPU** (an option on the IIsi)
- **Memory:** 8, 16, 32 or 64 MB on the SE/30 and IIcx; 4, 8, 16 or 32 MB on the IIci; 2, 5 or 17 MB
  on the IIsi (see
  [Memory and 32-bit mode](#memory-and-32-bit-mode))
- **Display:**
  - SE/30: the built-in 512×342 black-and-white screen
  - IIcx: Apple's Macintosh II Video Card, 640×480 in black and white, or 4, 16 or 256 colours or greys
  - IIci and IIsi: the built-in video, on the 640×480 colour monitor or the 12-inch RGB monitor (512×384),
    1 to 8 bits per pixel, or Apple's **Portrait Display** (640×870, 1 to 4 bits grey)
- **IIci RAM cache card** (32 or 128 KB) or none
- **Sound** (Apple Sound Chip)
- **Floppy disks (read/write):** 400K/800K GCR and 720K/1.44 MB MFM, in raw, DiskCopy 4.2 or
  MOOF images
- **SCSI hard disks** on IDs 0 and 1 (read/write, boot)
- **CD-ROM drive** on SCSI ID 3 (data discs)
- **ADB keyboard and mouse**
- **PRAM:** saved to an image file, loaded at core start, and wipeable from the OSD
- **The programmer's switch:** the OSD's **Interrupt (NMI / MacsBug)** is the interrupt button;
  with MacsBug installed it enters MacsBug at any time
- **Soft power** on the IIcx, IIci and IIsi: Shut Down turns the Mac off

### Not included

- Serial ports / LocalTalk
- CD audio
- External floppy drive
- Expansion cards (the SE/30's PDS slot; the IIcx's slots beyond the video card; the IIci's
  NuBus slots are empty)
- The IIsi's sound input
- On the IIcx, IIci and IIsi: the composite / S-Video (YC) output and ALSA audio, left out to make
  room in the FPGA

## Usage

1. Copy the newest core from [releases](releases) to the `_Computer` folder of your MiSTer SD
   card: `MacSE30_<date>.rbf`, `MacIIcx_<date>.rbf`, `MacIIci_<date>.rbf` or `MacIIsi_<date>.rbf` (any folder works;
   update_all puts them in `_Computer` and fetches each new version).
2. The ROMs (see [ROMs](#roms)) go in the core's games folder: `games/MACSE30`, `games/MACIICX`,
   `games/MACIICI` or `games/MACIISI`.
3. Place a bootable SCSI hard-disk image (`.vhd` / `.img`) or floppy image in the same folder.

Open the on-screen display with **F12**. The main page mounts the disks and sets the machine
(Memory and, by core, Model, Speed, Cache card and FPU); **Audio & Video** holds the picture's
settings and **Advanced** the PRAM, Mouse speed and Power switch. Settings the Mac reads at
startup take effect with **Apply and reset**; until then the OSD shows **Changes pending**.

**Aspect ratio** and **Scale** set the picture's shape and integer scaling. **Mouse speed**
slows a modern mouse (/2, /4, /8) toward the feel of Apple's. If you already set
`mouse_throttle` in `MiSTer.ini`, leave Mouse speed at Normal: the two divide one after the other.

## ROMs

The ROMs are not in this repository. update_all installs them from its BIOS database: turn the
BIOS database on in update_all's settings. Otherwise copy them yourself to the core's games
folder:

| file | contents | cores |
|---|---|---|
| `boot0.rom` | the 256 KB SE/30 ROM (checksum `$97221136`) | SE/30, IIcx |
| `boot0.rom` | the 512 KB Macintosh IIci ROM (checksum `$368CADFE`) | IIci |
| `boot0.rom` | the 512 KB Macintosh IIsi ROM (checksum `$36B7FB6C`) | IIsi |
| `boot1.rom` | the 8 KB video declaration ROM | SE/30 |
| `boot2.rom` | the 1 KB ADB transceiver firmware (342S0440-B); without it the keyboard and mouse do not work | SE/30, IIcx, IIci |
| `boot2.rom` | the 4352-byte Egret firmware (344S0100, or the later 341S0851); without it the Mac does not start | IIsi |
| `boot3.rom` | the 4 KB declaration ROM of the Macintosh II Video Card (342-0008-A) | IIcx |

The IIci's and IIsi's `boot0.rom` are different ROMs from the SE/30's and from each other: keep each in its own
core's folder.

## Floppy disks

The internal drive takes raw (`.dsk` / `.img`) and DiskCopy 4.2 images. Writes go back to the
image on the SD card.

It also mounts `.moof` images (Applesauce captures, up to 4 MiB): 400K and 800K GCR and 1.44 MB
MFM. Writes go back to the image on the SD card, unless the image is marked write-protected, in
which case it mounts read-only. Tracks the image doesn't contain, and tracks stored only as raw
flux, play as blank; anything written to them is lost, so don't format an image that has them.

Eject a disk from within the Mac before mounting another one. A disk mounted while another is
still in the drive waits until the Mac ejects the old one (or restarts). Meanwhile the old disk
is read-only: anything written to it fails with a disk error, and the Mac may then eject it by
itself.

## Hard disks and CD-ROM

`Mount SCSI-0` and `Mount SCSI-1` are hard disks at IDs 0 and 1. `Mount CD-ROM` takes ISO
or Toast images at ID 3; the System needs Apple's CD-ROM extension to read them. Start up
from a hard disk or a floppy: a hard-disk image needs an Apple partition map and driver (prepare
a blank image with Apple HD SC Setup); the CD-ROM is for data discs.

**Never mount the same image file in both SCSI slots.** The Mac then sees two disks sharing
every block, and each one's writes overwrite the other's directory: the image is quickly
destroyed. The core cannot detect it.

The drive is an AppleCD SC. Use Apple CD-ROM 5.1.7 or later (System 7.5.3 onward ships it,
and it runs on 7.1), or keep a disc mounted: versions 4.0.x and 5.0.1 poll an empty drive
and slow the Mac to a crawl, as on a real Mac.

## Memory and 32-bit mode

Select the memory in the OSD and use **Apply and reset**. The OSD offers what your SDRAM
module can hold; if MiSTer has not detected the module's size, only the smaller sizes.

- **SE/30 and IIcx:** 8 and 16 MB on a 32 MB module, up to 32 MB on a 64 MB module, up to
  64 MB on a 128 MB module. In 24-bit mode the Mac uses at most 8 MB. The SE/30 ROM is not
  32-bit clean: for 32-bit addressing install Apple's **MODE32** extension (with its installer)
  and turn 32-Bit Addressing on in the Memory control panel. Older software often fails in
  32-bit mode, as on a real SE/30.
- **IIci:** 4 and 16 MB on any module; 8 and 32 MB use both RAM banks and need a 64 MB or larger
  module. The IIci ROM is 32-bit clean: turn 32-Bit Addressing on in the Memory control panel
  to use more than 8 MB. The IIci's memory setting has moved: a core set before this release
  starts at 4 MB once.
- **IIsi:** 1 MB on the board plus the SIMMs, as on the real machine: 2 or 5 MB on any module,
  17 MB on a 64 MB or larger module. The IIsi ROM is 32-bit clean, as the IIci's.

## A/UX

A/UX 3.1 runs from a hard-disk image with A/UX installed, mounted as SCSI-0 or SCSI-1.

- Select **16 MB**.
- Shut A/UX down from the Finder before resetting the core or copying the image off the SD
  card: A/UX keeps recent writes in memory, and a reset loses them.
- When a Mac program crashes, A/UX restarts its Mac environment; Unix runs on.
- QuarkXPress 3.32 reports "Unable to access network" and quits. Turn AppleTalk off (Chooser:
  Inactive, and `/etc/appletalk -d` as root) and it runs.

## NetBSD

NetBSD 11.1 (mac68k) installs and runs with the **SBC** kernels (`INSTALLSBC` to install,
`GENERICSBC` to run). The `GENERIC` and `INSTALL` kernels hang at "waiting for devices:
scsibus0 sd0"; this is a bug in NetBSD's `ncrscsi` driver. At 1 bit per pixel (the SE/30's
screen, or the IIcx in black and white) NetBSD 11.1's console is blank; this is a NetBSD 11.1
bug, fixed in NetBSD's development branch. On the IIci, quitting X can panic the kernel:
NetBSD's `pmap_enter` mishandles physical page 0, where the IIci's frame buffer is, so a real
IIci does the same.

## PRAM

Copy the blank `MacSE30.nvr`, `MacIIcx.nvr`, `MacIIci.nvr` or `MacIIsi.nvr` from [releases](releases) to the
core's games folder and mount it with `Mount PRAM` (on the **Advanced** page) to keep the Mac's
settings. It is loaded at core start, and changes are saved automatically. `Mount PRAM`
restarts the Mac. `Wipe PRAM` clears it at the next **Apply and reset**. The clock is set from
MiSTer's time.

## Macintosh IIcx

The IIcx core is the same machine as the SE/30 core, with Apple's Macintosh II Video Card in
NuBus slot 9 in place of the built-in screen. Choose the colours or greys in the Monitors
control panel; the Mac keeps the setting in PRAM. The card's picture is 640×480 at 66.6 Hz;
with `vsync_adjust` 1 or 2 the HDMI output follows it.

**Model** makes the core a **Macintosh IIx**: the ROM reads the IIx's identity lines and the
Mac reports itself as a IIx. Everything else is the IIcx core: the same ROM, the 68030 and
68882, the video card in slot 9, and three slots where the real IIx has six (the others are
empty).

## Macintosh IIci

**Monitor** chooses the 640×480 colour monitor, the Portrait Display or the 12-inch RGB monitor
(512×384). The Mac reads the monitor at startup, so it takes effect with **Apply and reset**.
Set the colours or greys in the Monitors control panel. A Portrait Display chosen before this
release reads as 640×480 once: choose it again.

**Portrait rotated** turns the Portrait Display's picture a quarter turn, clockwise or
anticlockwise, for a monitor on its side; it takes effect at once. The analogue video output
stays upright. For even text, choose a scaler filter made for vertical displays in MiSTer's
video settings, and set `osd_rotate=1` or `2` in `MiSTer.ini` to turn the OSD as well. The
Portrait Display is much taller than the 640×480 screen: a faster tracking speed in the Mouse
control panel helps.

**Speed** is **Standard**, a real IIci's speed, or **Fast**: the CPU runs at twice the speed, and the memory, FPU and
floppy controller run faster too, for software that does not depend on timing.

**Cache card** fits Apple's RAM cache card (32 KB, or a 128 KB card) or leaves the slot empty.

## Macintosh IIsi

Meauxdal's core: the IIci's board at 20 MHz, with Apple's Egret microcontroller in place of the
ADB transceiver and the clock chip. Egret runs Apple's own firmware: it holds the keyboard and
mouse, the clock, the PRAM and the power, and starts the 68030.

**Memory**: the built-in video uses the 1 MB on the board, so programs loaded there run slower
than in the SIMMs, as on a real IIsi. System 7.5 needs 5 MB.

**FPU** fits the 68882 of Apple's adapter card, or leaves it out, as on most IIsi machines.
**Monitor** and **Speed** work as on the IIci. There is no cache card.

## Power

On the IIcx, IIci and IIsi, Shut Down turns the Mac off, leaving a dark screen. The OSD's reset turns it on
again (so does a keyboard's Power key, on the few keyboards that have one). With the
OSD's **Power switch** set to **Locked on**, Shut Down restarts the Mac instead, as with the
rear switch locked on.

## Keyboard

Alt is the Command (⌘) key and the Windows key is Option (⌥). Hold Shift after the startup
chime to start System 7 with extensions off.

## Building

Quartus Prime 17.0.2 Lite: open `MacSE30.qpf`, `MacIIcx.qpf`, `MacIIci.qpf` or `MacIIsi.qpf` and compile.
The 68882 microcode in `rtl/fpu/ucode` is built from `tools/fpu_ucode/ucode` with
`tools/fpu_ucode/asm.py`.

## Credits

- **Sorgelig**: the MiSTer framework (`sys/`, from [Template_MiSTer](https://github.com/MiSTer-devel/Template_MiSTer))
  and the [MacPlus core](https://github.com/MiSTer-devel/MacPlus_MiSTer)
- **Tobias Gubener**: the TG68K CPU core
- **apolkosnik**: the 68030 PMMU ([Minimig-AGA_MiSTer](https://github.com/apolkosnik/Minimig-AGA_MiSTer), branch `030_mmu2`)
- **Dani Sarfati**: the [MacLC](https://github.com/MiSTer-devel/MacLC_MiSTer) and
  [MacIIvi](https://github.com/danifunker/MacIIvi_MiSTer) cores, the source of several peripheral
  modules and the PMMU's route to the Macintosh
- **Meauxdal**: the Macintosh IIsi, MOOF floppy images, and the OSD menu's layout (from the LC 475 core)
- **Ulrich Riedel**: the 68HC05 core that runs the IIsi's Egret
- **Steve Chamberlin**: [Plus Too](http://www.bigmessowires.com/plus-too/), where the MacPlus core began
- **Bolle**: the reproduction of the SE/30's video PALs and the `macse30mlb` schematic redraw,
  which made the video readable

## Licence

GPL-2.0-or-later. The TG68K files are LGPL-3.0-or-later.
