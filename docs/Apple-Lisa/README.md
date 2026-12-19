# Apple Lisa for MiSTer

A hardware-accurate **Apple Lisa** (Lisa 1 / Lisa 2/5) core for the
[MiSTer FPGA](https://github.com/MiSTer-devel/Main_MiSTer/wiki) platform
(DE10‑Nano / Cyclone V).

This is a port of **[alexthecat123's LisaFPGA](https://github.com/alexthecat123/LisaFPGA)**
— an incredible chip‑for‑chip Lisa recreation originally built for a custom
Xilinx Artix‑7 board — to the MiSTer framework. **All of the credit for the Lisa
core itself goes to Alex**; this repository adapts that work to run on MiSTer
hardware (Quartus / Cyclone V, MiSTer video/audio/HPS I/O, and SDRAM). For the
original standalone board and its detailed documentation, see
[alexthecat123's LisaFPGA repo](https://github.com/alexthecat123/LisaFPGA).

The core simulates the real Lisa hardware: the Motorola 68000 (fx68k), the
6504 + COP421 I/O and keyboard microcontrollers, the 6522 VIAs, the Z8530 SCC,
the AM9512 FPU, the MMU, and the video state machine.

---

## Quick start

1. Copy `Apple-Lisa.rbf` to `/media/fat/_Computer/` (or wherever you keep cores)
   on your MiSTer SD card.
2. Put ProFile hard‑disk images under `/media/fat/games/Apple-Lisa/`.
3. Launch the core. It powers on automatically and boots from the mounted
   ProFile.

### Powering on and off — please read

The Lisa has a **soft power button**, and so does this core:

- **Press `F11` to turn the Lisa on or off.** Like the real button, it asks the running software to shut down, so the Lisa turns off only once that software has finished saving and lets it go.
- Once the Lisa is off, the screen goes dark, just like a real Lisa's. Press `F11` or use **Apply & Reset** to turn it back on.
- When you're done, **always power the Lisa off with `F11` before you quit the
  core or switch away.** This performs the Lisa's normal orderly shutdown, which
  flushes and parks the ProFile. If you just yank the core (reset / hard
  power‑off) while the OS is running, **you risk corrupting your disk image**,
  exactly like pulling the plug on a real Lisa.

A clean `F11` shutdown also means you won't get the "the startup disk was in use
when the Lisa failed" disk‑check dialog on the next boot.

### Mounting a ProFile disk

ProFile images live in `/media/fat/games/Apple-Lisa/` and are
**532‑byte‑per‑block** raw images (e.g. `profile.img` = 9728 × 532 bytes), named `.img`, `.image` or `.vhd`. Mount one from the OSD (`HDD`), or auto‑mount at launch with an `.mgl` file:

```xml
<mistergamedescription>
	<rbf>Apple-Lisa</rbf>
	<file delay="2" type="s" index="0" path="games/Apple-Lisa/Lisa Office System 3.0.img"/>
</mistergamedescription>
```

The core reports the number of complete 532-byte blocks in the raw image.
It rejects empty files, partial blocks and counts above 16,777,214. The last
512-byte host sector can be partial. Wait for disk activity to stop before
changing images, as a swap cancels pending transfers.

Blank 5, 10 and 15 MB images are in [blanks/ProFile-blanks.zip](blanks/ProFile-blanks.zip); see [blanks/README.md](blanks/README.md). The stock Lisa Office System ProFile driver treats counts above 30,000 blocks (about 16 MB) as a 5 MB drive. For larger images, use a system with the [large-drive driver patch](https://github.com/alexthecat123/LisaSourceCompilation#readme).

### Mounting a floppy disk (Sony 400K or experimental 800K)

By default the core emulates the Lisa's internal **Sony 400K 3.5″ floppy drive** (slot `S1`,
`Floppy (Sony)` in the OSD). **Both reading and writing work** — you can boot from
a floppy and save documents to one from the Office System desktop; writes are
flushed back to the disk image on the SD card.

The drive accepts **400K raw sector images** (409,600 bytes) and **400K Disk Copy 4.2**
images (409,684 bytes without tags or 419,284 bytes with tags). Use `Floppy (Sony)`
to open `.dc42`, `.dc`, `.image`, `.img` or `.dsk` files. Raw images have no place to
store the Lisa's sector tags. The drive supplies zeroes for those tags, so use
tagged Disk Copy 4.2 for Lisa disks that depend on them.

For MacWorks Plus, select **I/O ROM → A8**, **Sony Drive → 800K** and **Apply & Reset**. The bundled A8 supports both drive types. The experimental 800K drive accepts 400K disks as well as raw 800K images (819,200 bytes) and Disk Copy 4.2 images (819,284 bytes without tags or 838,484 with tags). Use writable copies for testing. Hardware verification is pending.

To save to a floppy from the desktop it must already be in Lisa Office System format — **formatting/initializing a blank floppy in the core does not work yet**. Mount an already‑formatted disk and drag documents onto it. As with the ProFile, let the drive settle after a save and power down cleanly with `F11`: a sector written immediately before an abrupt eject may not be flushed.

### Mounting a Twiggy disk (experimental)

Choose **Advanced → I/O ROM → 40 (Twiggy)** and **Apply & Reset**.
Use **Floppy (Twiggy)** to mount a copy of a Lisa 1 disk in the lower drive
(slot `S1`). The upper drive is empty. Return to **A8 (Sony)** for 3.5-inch disks.

Prefer a tagged Disk Copy 4.2 image (891,932 bytes, or 892,928 with archive
padding). The core also recognizes 871,424-byte raw and 871,508-byte tagless
Disk Copy images by size. Both store 851 sectors on side 0 followed by 851
on side 1. Tagless images cannot preserve Lisa metadata. Use preformatted
copies only. Guest boot and writes still need hardware testing.

### OSD options

**Video** contains the display controls. **Advanced** contains firmware, XL memory, Sony drive and LisaDAC options. ROM, RAM, drive and LisaDAC changes take effect only at **Apply & Reset**, not at the Lisa's own power switch. Until then, **Changes pending** shows in the main menu and on the Advanced page.

**Load CPU ROM** accepts a combined 16 KiB image in 68000 byte order.
**Load I/O ROM** accepts a 4 KiB image. Select the target revision first,
then load a `.rom` or `.bin` file. Loading resets the machine and replaces
only that bank until the core is reloaded. The core checks transfer length
in 16-bit words. It cannot identify the firmware revision or detect a
missing final byte if the host pads it.


- **RAM Size** — 512 KB / 1 MB / 1.5 MB / 2 MB. **Note:** the Lisa needs at least
  1 MB for the Office System; 512 KB is only useful for the boot ROM diagnostics.
- **XL RAM** (3A only) — experimental MacWorks expansion. Select **3A**, choose **3.875 MB** or **4 MB**, then use **Apply & Reset** and let the memory test finish. Both sizes override RAM Size. **Off** or the H ROM restores the standard size on reset. Use 3.875 MB for MacWorks Plus 1.0.15. Guest compatibility and MiSTer hardware operation remain unverified.
- **CPU Speed** — 1× (the real ~5 MHz Lisa), 2×, 3×, or experimental 4× (~20 MHz).
  The higher speeds also increase the video refresh rate. If you see display
  artifacts or instability at 4×, switch back to 3×.
- **Aspect Ratio / Scale** — standard MiSTer scaler options. "Original" gives the Lisa's ~4:3 screen for 720×364, or square pixels for 608×431.
- **CPU ROM / I/O ROM** — select ROM revisions. The 3A CPU ROM is the Macintosh XL Screen Kit's, and it switches the display to the kit's 608×431 square-pixel mode (for MacWorks XL/Plus); the H ROM gives the stock 720×364.
- **Monitor** — paper‑white, green, or amber CRT emulation.
- **LisaDAC** (Advanced) — fits a Neville & Steele LisaDAC sound card in an expansion slot, so Mac programs under MacWorks Plus can play sound. Choose **Slot 2**, use **Apply & Reset**, and install the card's **LisaDAC Startup** INIT in MacWorks Plus. See [LISADAC.md](docs/LISADAC.md). Hardware testing is pending.

### Experimental 480i CRT build

An experimental 480i build for 15 kHz CRTs lives on the [`tv525` branch](../../tree/tv525). It is optional and not part of the main core.

### Experimental fast boot for development

Run `python tools/fastboot.py local/fastboot` from the repo root with a new
output directory. It generates interleaved 16 KB H and 3A images and their
split CPU ROM files. To build a fast-boot core, copy the four generated
`.mem` files over the matching files in `rtl/` **in a separate project copy**
and compile that copy in Quartus. The CPU ROMs are embedded in the RBF.

Both revisions skip the full RAM pattern and address sweeps on cold and
warm starts, including extended passes. The ROM checksum, RAM sizing,
low-memory and screen checks, and I/O diagnostics still run. The skipped
tests normally leave the tested memory filled with `FF`. Its contents can
now vary or persist across resets. Use the stock build for diagnostics
and to reproduce guest issues. These images target the MiSTer SDRAM core
and have not been verified on hardware.

### Keyboard & mouse

- USB keyboard and mouse work directly through MiSTer's HPS.
- The host **Alt** key maps to the Lisa **Apple/⌘** key.
- **Caps Lock** lights the Caps Lock LED on your USB keyboard when it's engaged
  on the Lisa.
- `F11` = power button (see above). `F12` = MiSTer OSD.

### Serial ports & terminal software

Both of the Lisa's serial ports (Serial A and Serial B, driven by the Z8530 SCC)
are bridged to the MiSTer **UART**, so terminal programs such as **LisaTerminal**,
and serial tools under the Workshop, can talk to the outside world.

- **Baud** is selectable in the OSD (**Serial speed**): 19200 / 9600 / 4800 /
  2400 / 1200 / 300. **It must match the baud you set in the Lisa software** — if
  the two differ you get garbage or repeated characters. On the Lisa itself,
  19200 is only available on **Serial B** (Serial A's baud clock tops out lower);
  LisaTerminal will point this out, so Serial B is the usual choice.
- The MiSTer **UART mode** selects what the host side is connected to — a login
  console, a modem/telnet bridge, MIDI, etc. — the standard MiSTer UART options.
- Both Lisa ports share the single MiSTer UART, so you can't actively transmit on
  Serial A and Serial B at the same time (fine for normal single‑terminal use).

### Video output

HDMI always shows the scaled, standard‑timing picture. The **analog VGA** output
mirrors that same scaled signal (the Lisa's native ~22.75 kHz horizontal rate is
below what a VGA monitor can lock to, so the raw raster can't be sent directly).

### Clock / calendar

The core seeds the Lisa's COP real‑time clock from your MiSTer's clock at
power‑on. Because the Lisa's clock format only spans 16 years (1980–1995), the
**year reads 1994 for 2026**, etc. — this is inherent to the Lisa hardware; the
month, day and time are correct.

---

## Status

Working: boots the Lisa Office System to the desktop with clean, stable 720×364
video on **HDMI and analog VGA**; keyboard and mouse; ProFile hard‑disk
emulation; **Sony 400K floppy read and write**; **Z8530 serial ports (LisaTerminal
etc.)**; SDRAM; 1×/2×/3× CPU speeds; auto power‑on and `F11` soft power‑off.

Not yet working: **formatting / initializing a blank floppy** inside the core
(mount an already‑formatted disk to read or write it).

---

## Credits

- **[alexthecat123](https://github.com/alexthecat123/LisaFPGA)** — the entire
  Apple Lisa FPGA core, ROM handling, ProFile /
  [ESProFile](https://github.com/alexthecat123/ESProFile) emulation, and the
  original hardware design. This project would not exist without that work.
- **[fx68k](https://github.com/ijor/fx68k)** by Jorge Cwik — cycle‑accurate 68000.
- **T80** Z80 core (Daniel Wallner, MikeJ, Sorgelig and contributors) for the LisaDAC's Z80.
- The **[LisaDAC reproduction](https://github.com/warmech/lisa-lisadac)** project for the card's schematic and ROM dumps, and Daris A. Nevil for the original card.
- The **T400 / COP421** and **6502** cores, and the **6522**, **Z8530**, and
  **AM9512** implementations used by the Lisa core.
- The **[MiSTer](https://github.com/MiSTer-devel/Main_MiSTer)** project and its
  framework (`sys/`, hps_io, ascal scaler) by Sorgelig and contributors, plus
  Sorgelig's SDRAM controller.

## License

Follows the licensing of the upstream LisaFPGA project and the individual cores
it incorporates (see their repositories). Apple Lisa ROMs and disk images are
the property of their respective owners and are not included here.
