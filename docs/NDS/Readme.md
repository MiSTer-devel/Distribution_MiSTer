# Nintendo DS for MiSTer

Plays Nintendo DS games, and DSi games that were sold as downloads (DSiWare). It is a port of [openfpga-NintendoDS](https://github.com/GuardianSoul/openfpga-NintendoDS) by GuardianSoul.

## Setting up

Keep your MiSTer up to date. Online play, cheats, the gyro, the touchpad settings, real microphones and fast loading of 512 MB games need a MiSTer main program that supports this core. With an older one the core works without them.

You need a MiSTer with a 32 MB SDRAM module or larger. DSi games need 64 MB or more.

Put your games into `games/NDS`. The other files are optional and go into the same folder:

| File | What it is |
| --- | --- |
| `*.nds` | your games |
| `boot2.rom` | font that some DSi games need, in [`releases`](releases) |
| `boot1.vhd` | keeps the DS's own settings. An up-to-date MiSTer makes it for you, and a blank one is in [`releases`](releases) |
| `boot0.rom` | DS ARM9 BIOS, 4 KB |
| `boot1.rom` | DS ARM7 BIOS, 16 KB |

The core has an open source BIOS built in, so games run without any BIOS files. *System → BIOS* on *Auto* uses your files if they are there, and *Built-in* ignores them. The choice takes effect on reset. Changing *Boot To* resets the DS by itself. *Boot To → DS Menu* needs both real BIOS files and a firmware dump from a DS, saved as `boot1.vhd`.

## Games

Encrypted and decrypted dumps both work. DSi games are picked from the same list as the others. Games that use the camera start, but it only shows black.

Full 512 MB files, such as Pokémon Black 2 and White 2, load in well under a minute. Four Japanese games are too large for the core.

## Save states

Pick a *State Slot* on the main page, then *Save State* or *Load State*. On the keyboard, F1 to F4 load slots 1 to 4, and Alt with the same keys saves to them.

## Cheats

Action Replay codes, in MiSTer's cheats menu. Put the cheat database `usrcheat.dat` into `cheats/NDS`.

The chosen cheats together may have 256 codes. Codes that contain machine code (C1, C2) don't run, and DSi games take no cheats. Some codes change the game or its save for good, so keep a copy of the save.

## Online play

Games that used Nintendo WFC go online through your MiSTer's own network connection. There is nothing to set up: games find an access point named *MiSTer*. They connect to [WiiLink WFC](https://wfc.wiilink24.com), which replaces Nintendo's closed servers. To use another service, enter its DNS address in the game's own WiFi settings.

If a game says that there is no access point, your `boot1.vhd` is from an older version. Choose *Search for an Access Point* in the game's WiFi settings once, and pick *MiSTer*.

Local wireless doesn't work, neither with a DS nearby nor between two MiSTers. Two MiSTers can play against each other online.

## Display Options

| Setting | Choices |
| --- | --- |
| Screen Layout | Side by Side, Stacked, Single, or HDMI+Analog for one screen on each output |
| Screen Sizes | Equal, or Large + Small |
| Primary Screen | Top or Bottom: the screen that comes first, is large, is shown alone or goes to HDMI, depending on the layout |
| Screen Gap | None, or 8 to 96 pixels between the screens |
| Screen Rotation | None, or Left or Right for games played with the DS held like a book. D-pad and cursor turn too, unless *Rotate Controls* is off |

### On a CRT

Use *Single*, so that one screen fills the picture in its right shape. *Side by Side* shows both, but narrow. With Direct Video off, *HDMI+Analog* gives each display its own screen.

The other layouts, rotation and the gap work on HDMI, and on analog video with `vga_scaler=1`.

### With Direct Video

With `direct_video=1`, *Direct Video Target* chooses what the HDMI port feeds:

- *CRT*, the default, sends native 15 kHz video.
- *Scaler* sends 31 kHz video to an external scaler, which then does the scaling and effects. The native analog output is off.

*Scaler* has its own layout settings and starts with both screens side by side. *Screens* picks *Both* or *Single*. Only 480 lines are available, so with both screens you can use one of *Stacked*, *Large + Small* and *Screen Rotation* at a time, and the menu greys out the others. If your saved settings combine them, rotation wins, then stacking. Every gap fits, and a single screen can always turn.

## Controls

The DS's buttons are mapped as usual, and the left stick is a second D-pad. The right stick or a mouse moves the cursor on the bottom screen. The Touch button or a mouse button touches.

| Button | What it does |
| --- | --- |
| Touch | Puts the pen down |
| Swap / Peek | Tap to swap the screens. This shows the other screen in *Single*, and makes it the large one in *Large + Small*. Hold to switch only until you let go |
| Toggle Single Screen | Switches between one screen and the chosen layout. If that is *Single*, it switches to *Side by Side* |
| Modifier + D-pad | Moves the cursor |
| Modifier + A | Touches |
| Modifier + B | Blows into the microphone |
| Modifier + X | Closes the lid while held. *Lid* on the main page keeps it closed |
| Modifier + Y | Same as Swap / Peek |
| Modifier + Select | Same as Toggle Single Screen |
| Modifier + Touch | Turns Touch Lock on or off |

**Touch Lock** keeps the pen down for you, for games where you aim with the stylus. The cursor shows in red for a second, then hides while you aim. Hold Touch to lift the pen, see the cursor and move it without dragging, and let go to put the pen down again. The lock works even when only the top screen is shown. Resetting the DS, loading a game or restoring a state turns it off.

**Touch Controls** in the menu has the stick settings. *Touch Stick* swaps the two sticks. With *Return to Center* the cursor follows the stick's position and goes back to the middle when you let go, and *Stick Range* sets how far it goes.

**Gyro Cursor** moves the cursor by moving the controller, if it has a gyro. With *Gyro Motion* you choose how the cursor goes left and right: *Tilt* leans the controller like a steering wheel, *Turn* points it. Hold Modifier to turn back to the middle without moving the cursor.

**Touchpad** is for a DualShock 4 or DualSense. As a *Mouse* the pad moves the cursor along. As a *Pointer*, a place on the pad is a place on the bottom screen, and pressing the pad touches. As a *Touch Screen*, your finger touches at once.

**Microphone.** Games hear a USB microphone, or the one in a DualSense that is connected by cable. It is only on while a game listens.

## GBA slot

Some DS games look for a GBA game in the second slot. Pokémon games, for example, can move Pokémon out of a GBA save. Choose *System → Load GBA Game*, pick its save if needed, then reset.

With no GBA game picked, the slot holds a Rumble Pak for the games that support it. To play GBA games themselves, use the GBA core.
