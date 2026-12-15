# Virtua Racing for Wii

Virtua Racing (Sega, 1992, Arcade), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code.

## Download

Get `virtuaracing.zip` from [Releases](../../releases/latest).

## Bring your own ROMs

WiiRevs doesn't include or link to any game ROMs. You need the game's ROM files, as the MAME `vr` set, plus the Model 1 I/O board's `epr-14869.25` (MAME's `model1io`), dumped from a board you own. [ROMS.md](ROMS.md) lists them with their checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `virtuaracing.zip` to the root of the SD card. That gives you `apps/virtuaracing/`.
3. Copy your `vr` ROM files into `sd:/wiirevs/virtuaracing/`, and `epr-14869.25` into `sd:/wiirevs/model1io/`.
4. Start Virtua Racing from the Homebrew Channel.

No room on the card? Both folders can go on a USB drive instead, as `usb1:/wiirevs/virtuaracing/` and `usb1:/wiirevs/model1io/` (the app stays on the SD card). When both have the game, the SD card's is used.

The game checks its files when it starts and says which are missing.

## Controls

Hold the Wii Remote sideways, D-pad on the left. Tilt it (or press the D-pad up and down) to steer, 1 accelerates, 2 brakes, the D-pad's right and left shift up and down, A changes the view, + starts, - inserts a coin. A GameCube controller or a Classic Controller steers with the stick: A and B accelerate and brake, R and L shift, X changes the view. HOME (Z on the GameCube controller) opens the menu: controls, picture, picture width (Full for flat screens, CRT to keep the sides on a CRT), volume, free play and the arcade's own Test Mode.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Virtua Racing is a trademark of Sega. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by either.

Third-party licences are in `apps/virtuaracing/licenses/`.
