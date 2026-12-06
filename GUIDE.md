# Magnus Opus N64 - Guide

Back to the [main page](README.md).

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
| D-pad up | report a problem: saves a state, the picture and the log in `reports/` |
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
| `reports/` | problem reports (Select + D-pad up) - attach the folder when you report a problem |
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

