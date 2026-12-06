<p align="center"><img src="images/icon.png" alt="Magnus Opus N64" width="480"></p>

<h1 align="center">Magnus Opus N64</h1>

<p align="center"><b>Written by Claude Opus 5.5, Directed by SuperGhetto</b></p>

A Nintendo 64 emulator for the PlayStation 3, coded from the ground up. It uses the
PS3's own hardware for the work: the N64 CPU is recompiled for the PS3's main processor, the N64's
graphics and sound processor runs on the SPUs, and pictures are drawn by the PS3's GPU at two to four
times the N64's resolution.

No code from other emulators is used. No games are included: you need your own ROM files.

<p align="center"><b>290 of 290 tested games play</b> - see the <a href="GAMES.md">full games list</a><br>
<a href="../../releases/latest"><b>Download the latest version</b></a> · <a href="GUIDE.md">Guide</a> · <a href="../../issues">Report a problem</a></p>

## Screenshots
Real captures from a PS3, at the default settings (2x resolution):

<table>
<tr>
<td align="center"><img src="images/shots/super-mario-64.jpg" alt="Super Mario 64" width="400"><br><sub>Super Mario 64</sub></td>
<td align="center"><img src="images/shots/mario-kart-64.jpg" alt="Mario Kart 64" width="400"><br><sub>Mario Kart 64</sub></td>
</tr>
<tr>
<td align="center"><img src="images/shots/goldeneye-007.jpg" alt="GoldenEye 007" width="400"><br><sub>GoldenEye 007</sub></td>
<td align="center"><img src="images/shots/paper-mario.jpg" alt="Paper Mario" width="400"><br><sub>Paper Mario</sub></td>
</tr>
<tr>
<td align="center"><img src="images/shots/1080-snowboarding.jpg" alt="1080° Snowboarding" width="400"><br><sub>1080° Snowboarding</sub></td>
<td align="center"><img src="images/shots/wave-race-64.jpg" alt="Wave Race 64" width="400"><br><sub>Wave Race 64</sub></td>
</tr>
<tr>
<td align="center"><img src="images/shots/f-zero-x.jpg" alt="F-Zero X" width="400"><br><sub>F-Zero X</sub></td>
<td align="center"><img src="images/shots/beetle-adventure-racing.jpg" alt="Beetle Adventure Racing!" width="400"><br><sub>Beetle Adventure Racing!</sub></td>
</tr>
</table>

## Features at a glance

### Built for the PS3's hardware
- **CPU recompiler.** The N64's processor code is translated into native PS3 (Cell PPU) code as the
  game runs - several times faster than interpreting it, with the same cycle timing as the exact
  interpreter.
- **The N64's signal processor on the SPUs.** The RSP (graphics and sound microcode) runs on one of the
  Cell's SPUs, in real time, alongside the main processor.
- **Fast graphics (HLE).** The common N64 graphics microcodes (Fast3D, F3DEX, F3DEX2, S2DEX and their
  variants) are run directly on an SPU, with anything unusual handed to the full RSP emulation.
- **Drawn by the PS3's GPU.** The RSX graphics chip draws every frame at 2x to 4x the N64's resolution -
  chosen automatically per game (about 200 games at 4x) - with anti-aliasing. A pixel-exact software renderer, spread over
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
- **Sharp 2D** - text, HUDs, icons and sprites enlarged smoothly but faithfully to the N64's own art.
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
`MagnusOpusN64-<version>.zip` and unzip it (see Installing below). Updates after that can be installed from
the app itself (Settings -> System).

## Requirements
- A PS3 that runs homebrew (tested on Cobra CFW 4.93 with webMAN MOD).
- N64 ROM files: `.z64`, `.v64` or `.n64` (big-endian, byte-swapped and little-endian all work),
  also inside `.zip` files (the first ROM in the archive).

## Installing
The download is laid out like the PS3's own internal drive, so there are two ways to install:

**A. Copy the folders (no package install needed)** - copy the *contents* of the zip's `dev_hdd0` folder onto
the PS3's `/dev_hdd0/` (FTP such as FileZilla to webMAN's FTP server, webMAN's file manager, or a USB file
manager; allow it to merge), then start **Magnus Opus N64** from the Game column.

**B. Install the package** - copy `MagnusOpusN64-<version>.pkg` to a USB drive (or `/dev_hdd0/packages/`), install
it with **Package Manager -> Install Package Files**, then start it from the Game column.

Always start it from its own icon in the Game column. Put your games in `/dev_hdd0/magnusopus-n64/roms/`.

## Using it
The **[full guide](GUIDE.md)** covers where to put your games, the game list, the controls and every
shortcut, all the settings, and how saves work (including bringing your own save files over).

## Known issues
> **Please note:** every game in the list was started on a real PS3 and played for about a minute
> (menus, intros and the first part of play) by an automatic test - not played through from start to
> finish. Problems can still show up later in a game. If you run into one, please
> [report it](../../issues/new/choose) so it can be fixed.

- **Perfect Dark:** the screens before the title are not shown (the game sets an unusual video window). The game
  itself plays and looks right.
- **Kirby 64 - The Crystal Shards:** a faint flicker can still show on a few edges.
- **Slower spots:** a few very busy scenes can still run a little below the real N64's speed (for example the
  busiest fights of Killer Instinct Gold).
- Leaving games and starting new ones many times in a row can very rarely freeze the PS3 a little after the exit
  (in the final test: 1 freeze in 58 exits). If it happens, restart the PS3.

Found something else? Press **Select + D-pad up** in the game - it saves a problem report (state, picture, log) in
`/dev_hdd0/magnusopus-n64/reports/` - then [open an issue](../../issues/new/choose) and attach that folder.

## License
Magnus Opus N64 is free to download and use. Copyright (c) 2026 SuperGhetto, all rights reserved:
please don't re-upload or sell it - link to this page instead. The source code is not public at this time.
The menu's title font (Baloo 2) is used under the SIL Open Font License (included in every download).
Nintendo 64 is a trademark of Nintendo; PlayStation 3 is a trademark of Sony Interactive Entertainment.
This project is not affiliated with either.
