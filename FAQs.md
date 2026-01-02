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
| PC Engine | PCEHawk | Beetle PCE Fast, built after [this PR](https://github.com/libretro/beetle-pce-fast-libretro/pull/236) |
| SNES | Snes9x | Snes9x |
| GBx, GBA | mGBA | mGBA |
| NDS | MelonDS | MelonDS |
| Saturn | Saturnus  |  |
| PS1 | Nymashock |  |


To change default cores in BizHawk, use the menu "Config->Preferred Cores". Then restart.


## How can I use this to translate game X?

See the [mini guide](https://github.com/eadmaster/RetroSubs/wiki/RetroSubs-Maker-Guide).

## Why not statically patch the ROM directly?

Because it's easier and faster with Lua scripting, since you are avoiding most traditional ROM hacking issues, like space limitations, text compression, font replacement, pointers rewriting, etc.

[Long explanation of the differences](https://youtube.com/watch?v=9gXbcYPYpaY)
