# Magnus Opus N64

**Written by Claude Opus 5.5, Directed by SuperGhetto**

A Nintendo 64 emulator for the PlayStation 3, coded from the ground up. It uses the
PS3's own hardware for the work: the N64 CPU is recompiled for the PS3's main processor, the N64's
graphics and sound processor runs on the SPUs, and pictures are drawn by the PS3's GPU at twice the
N64's resolution or more.

No code from other emulators is used. No games are included: you need your own ROM files.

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
