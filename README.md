<p align="center"><img src="images/icon.png" alt="Magnus Opus N64" width="480"></p>

<h1 align="center">Magnus Opus N64</h1>

<p align="center"><b>Written by Claude Opus 5.5, Directed by SuperGhetto</b></p>

A Nintendo 64 emulator for the PlayStation 3, coded from the ground up. It uses the
PS3's own hardware for the work: the N64 CPU is recompiled for the PS3's main processor, the N64's
graphics and sound processor runs on the SPUs, and pictures are drawn by the PS3's GPU at twice the
N64's resolution or more.

No code from other emulators is used. No games are included: you need your own ROM files.

## Features at a glance

### Built for the PS3's hardware
- **CPU recompiler.** The N64's processor code is translated into native PS3 (Cell PPU) code as the
  game runs - several times faster than interpreting it, with the same cycle timing as the exact
  interpreter.
- **The N64's signal processor on the SPUs.** The RSP (graphics and sound microcode) runs on one of the
  Cell's SPUs, in real time, alongside the main processor.
- **Fast graphics (HLE).** The common N64 graphics microcodes (Fast3D, F3DEX, F3DEX2, S2DEX and their
  variants) are run directly on an SPU, with anything unusual handed to the full RSP emulation.
- **Drawn by the PS3's GPU.** The RSX graphics chip draws every frame at 2x the N64's resolution by default
  (1280x960) and up to 4x (2560x1920), with anti-aliasing. A pixel-exact software renderer, spread over
  several SPUs, is there too.
- **Runs at real N64 speed.** Most games play at the frame rate they had on the original console or
  better (many N64 games were made to run at 20-30 frames a second).

### Multiplayer and controllers
- **Up to 4 players** - each extra PS3 controller becomes N64 controller 2, 3 or 4, in the order the
  PS3 numbers them, for the N64's multiplayer games.
- **Full button mapping** - choose which PS3 button presses each N64 button.
- **Analog stick tuning** - dead zone and stick range, so the stick feels like the N64's.
- **Dual analog** for GoldenEye and Perfect Dark's two-stick control styles: the right stick works as the
  second stick.
- **Rumble Pak** - the PS3 controller vibrates when a game uses it, with three strengths.
- **Controller Pak** - games that save to the memory card get a formatted one, automatically, per game.
- The **C buttons** are on the right stick (and on Triangle / Circle), **Z** on L2 or R2.

### Saving
- **Every cartridge save type:** EEPROM (4 Kbit and 16 Kbit), SRAM, FlashRAM and Controller Pak - picked
  automatically for each game.
- **Save states: 10 slots per game**, saved and loaded in a second with Select + R1 / Select + L1.
- **Resume games** - going back to the game list remembers where you were; the game continues from there.
- **Standard save files** - the same raw format most N64 emulators use, so you can bring your saves over.

### Picture
- **Display filters:** sharp, pixel, smooth, scanlines, CRT with a shadow mask and curved CRT, with
  adjustable scanlines, mask strength and tube curvature.
- **Aspect ratio:** 4:3, 4:3 sharp (whole-number scaling) or 16:9 stretched.
- **Brightness, colour and zoom** (crop the black borders many games leave).
- **Original 16-bit colour** - the N64's own colour depth and dither pattern, if you want it exactly as it
  looked on a CRT.
- **Sharp 2D** - text, sprites and HUDs redrawn at twice the detail.
- **HD texture packs** - GLideN64 / Rice PNG packs, used as they are.
- **Seamless 3D** - the small gaps N64 games leave between polygons are closed at high resolution.
- **On-screen speed display** and **screenshots** (Select + L2).

### Convenience
- **Fast-forward** - hold Select + R2 to get past slow parts.
- **A modern game list** - favourites, recently played, jump by letter, a picture for each game (taken
  from your own play), and your last game remembered.
- **Per-game settings** - any setting can be changed for one game only.
- **ROM patches** - put `.ips` / `.bps` patches (translations, mods) next to a game; each shows up as its own
  entry in the list.
- **Cheat codes** in GameShark format, from cheat files you add yourself (none are included).
- **Games from the hard drive, a USB drive or inside `.zip` files**, in every ROM byte order.
- **Menu in 13 languages** - English, Spanish, French, German, Italian, Portuguese, Dutch, Polish, Russian,
  Japanese, Korean, Simplified and Traditional Chinese (or follow the PS3's own language).
- **Original menu music** - three songs written for Magnus Opus (or silence).
- **Customisable shortcuts** - every Select + button shortcut can be moved to another button.
- **PAL and NTSC games**, each at its own 50 / 60 Hz timing; the 4 MB Expansion Pak is built in.

## Download
Get the newest version from the [Releases page](../../releases/latest): download
`MagnusOpusN64-<version>.zip`, unzip it and install the `.pkg` inside (see Installing below).

## Requirements
- A PS3 that runs homebrew (tested on Cobra CFW 4.93 with webMAN MOD).
- N64 ROM files: `.z64`, `.v64` or `.n64` (big-endian, byte-swapped and little-endian all work),
  also inside `.zip` files (the first ROM in the archive).

## Installing
1. Copy `MagnusOpusN64.pkg` to a USB drive (or `/dev_hdd0/packages/`) and install it with
   **Package Manager -> Install Package Files**.
2. Start **Magnus Opus N64** from the Game column of the XMB.

On the first start the app makes its folder, `/dev_hdd0/magnusopus-n64/`.

## Where to put your games
The game list shows every ROM it finds in these folders (the first one wins when a file is in two):

| Folder | |
|---|---|
| `/dev_hdd0/magnusopus-n64/roms/` | the app's own folder - copy games here by FTP or with a file manager |
| `n64/` or `roms/n64/` on a USB drive | e.g. `/dev_usb000/n64/` |

## The game list
| Button | |
|---|---|
| D-pad up / down | choose a game (left / right: a page at a time, L2 / R2: by first letter) |
| Cross or Start | play it |
| Triangle | add to / remove from favourites |
| Square | show all games, favourites or recently played |
| Select | this game's own settings (they override the main ones for it) |
| L1 / R1 | switch between the game list, the settings and the button mapping |
| Circle twice | quit to the XMB |

The game you played last is remembered (System -> Start with the last game starts it straight away).

## Controls in a game
| N64 | PS3 |
|---|---|
| Analog stick | Left stick |
| A / B | Cross / Square |
| Z | L2 or R2 |
| L / R | L1 / R1 |
| Start | Start |
| D-pad | D-pad |
| C buttons | Right stick (also Triangle = C-up, Circle = C-down) |

Every button can be changed in Settings -> Input -> Button mapping. Players 2-4 use further
controllers (Settings -> Input -> Players 2-4). A Rumble Pak is plugged in for games that use one;
it vibrates the controller.

**Shortcuts** - hold Select and press (changeable in Settings -> Shortcuts):

| Select + | |
|---|---|
| R1 / L1 | save state / load state |
| D-pad right / left | next / previous save state slot (10 per game) |
| Triangle | back to the game list |
| Square | next display filter |
| Circle | aspect ratio |
| L2 | game screenshot |
| R2 (hold) | fast-forward |
| R3 | dual analog (right stick as the C buttons or as a second stick) |
| Start + L1 + R1 | quit to the XMB |

## Settings
- **Display:** filters (sharp, pixel, smooth, scanlines, CRT with shadow mask, curved CRT), aspect
  ratio (4:3, 4:3 sharp at whole-number scale, 16:9 stretched), brightness, colour, original 16-bit colour,
  zoom, an on-screen speed display.
- **Graphics:** internal resolution, anti-aliasing, sharp 2D upscaling, texture packs.
- **Audio, Input, Shortcuts, System** (languages: English, Spanish, French, German, Italian,
  Portuguese, Dutch, Polish, Russian, Japanese, Korean, Simplified and Traditional Chinese).
- **Emulation:** options for games that need them; the defaults suit nearly every game.

## Saves and other files
Everything lives in `/dev_hdd0/magnusopus-n64/`:

| Folder | |
|---|---|
| `saves/` | the games' own saves (EEPROM, SRAM, FlashRAM, Controller Pak), one set per game |
| `states/` | save states |
| `screenshots/` | screenshots |
| `texpacks/<game name>/` | HD texture packs (Rice / GLideN64 PNG names), one folder per game, named as in the ROM header (e.g. `GOLDENEYE`) |
| `mods/<rom file name>/` | ROM patches (`.ips`, `.bps`) - each one shows up as its own entry in the list |
| `games/` | per-game settings |
| `log.txt` | the last run's log - send it along when you report a problem |

### Save files
A game's saves are named after the game's name in the ROM header (letters and digits kept, anything
else turned into `_`), e.g. `saves/GOLDENEYE.eep`:

| File | What | Size |
|---|---|---|
| `.eep` | EEPROM | 512 or 2048 bytes |
| `.sra` | SRAM | 32768 bytes |
| `.fla` | FlashRAM | 131072 bytes |
| `.mpk` | Controller Pak | 32768 bytes |

They hold the data as the cartridge does (no header), as most other N64 emulators store them. To bring
a save over: start the game once and save in it, so you see the file's exact name, then replace that file
with yours (renamed to the same name, same size) while the game isn't running.

## How well it runs
In the automatic console test ([GAMES.md](GAMES.md)), 266 of 267 games start and play (menus, intros and
the first minutes of play with buttons pressed for them).
Most games run at the speed of a real N64 or faster; a few demanding scenes are slower.
Found a problem? Open an issue on this page and attach `log.txt`.

## License
Magnus Opus N64 is free to download and use. Copyright (c) 2026 SuperGhetto, all rights reserved:
please don't re-upload or sell it - link to this page instead. The source code is not public at this time.
The menu's title font (Baloo 2) is used under the SIL Open Font License (included in every download).
Nintendo 64 is a trademark of Nintendo; PlayStation 3 is a trademark of Sony Interactive Entertainment.
This project is not affiliated with either.
