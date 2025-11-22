## Retrosub is not loaded/found
Try to copy the `.retrosub` file next to the associated ROM/cue file, and rename so it matches the filename.
e.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).retrosub`

## Text looks too small or pixelated on Linux
Well-known issue with Bizhawk, [workaround here](https://github.com/TASEmulators/BizHawk/issues/1430#issuecomment-3261926302).

## Text stuck onscreen, or not appearing after a savestate load
Solution: reload the lua script.	

## Unable to find domain XXX Error
Use these emulation cores:

| System | BizHawk | RetroArch |
| ------------ |------ | ------------ |
| PC Engine | PCEHawk | Beetle PCE Fast core built after [this PR](https://github.com/libretro/beetle-pce-fast-libretro/pull/236) |
| NES | | (none) |
| SNES | Snes9x  | [Snes9x](https://github.com/libretro/snes9x/) |
| GBx, GBA | mGBA  | [mGBA](https://github.com/libretro/mgba/) |
| NDS | MelonDS | MelonDS |
| Saturn | Saturnus  | (none) |
| PS1 | Nymashock | (none) |


To change default cores in BizHawk, use the menu "Config->Preferred Cores". Then restart.


## How can I use this to translate game X?

The usual process consists of 4 steps:

 1. **Text extraction** (not really required, but recommended)
    - Recommended tools: an hex editor with custom text encodings support like [ImHex](https://github.com/WerWolv/ImHex). Other [common romhacking tools](https://eadmaster.altervista.org/wordpress/archives/590).
 2. **Find the RAM areas to hash**
    - Recommended tools: [Mesen2](https://github.com/SourMesen/Mesen2), and its [excellent Tile Viewer](https://i.imgur.com/FPfOjTT.png) (makes it very easy to find where the text is rendered in RAM).
 3. **Dialog design, translation and hashes generation**
    - Recommended tools: [BizHawk](https://tasvideos.org/Bizhawk) and the [RetroSub Maker script](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs_maker.lua), your favorite graphics editor (used to find the correct screen coordinates and colors).
 4. **Testing and release**
    - Recommended tools: [BizHawk](https://tasvideos.org/Bizhawk) and the [RetroSub script](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua) (enable debug mode and manually reload after every change, check the console for errors), your favorite text editor with markdown support.

> [!TIP]
> For an easy start look at the [examples](https://github.com/eadmaster/RetroSubs/wiki/Examples).

## Why not statically patching the ROM directly?

Because it is easier, since you are avoiding most traditional ROM hacking issues, like space limitations, text compression, font replacement, pointers rewriting, etc.

[Long explanation of the differences](https://youtube.com/watch?v=9gXbcYPYpaY)


<!--
## Can be used on real hardware?

Possibly with some modding, yes, but it depends on the machine hardware capabilities (unlikely on 8-bit and 16-bit systems).
To investigate https://github.com/C0mposer/C-Game-Modding-Utility
-->