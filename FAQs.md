## Retrosub not loaded/found
Try to copy the `.retrosub` file next to the associated ROM/cue file, and rename so it matches the filename.
e.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).retrosub`

## Text looks too small or pixelated on Linux
Well-known issue with Bizhawk, [workaround here](https://github.com/TASEmulators/BizHawk/issues/1430#issuecomment-3261926302).

## Text stuck onscreen, or not appearing after a savestate load

Solution: reload the lua script ([shot](https://github.com/user-attachments/assets/8b65e6f0-33c0-4e36-8019-1539c3995f0a))

## Unable to find domain XXX Error
Use these emulation cores:

| System | BizHawk | RetroArch |
| ------------ |------ | ------------ |
| PC Engine | PCEHawk | Beetle PCE Fast, built after [this PR](https://github.com/libretro/beetle-pce-fast-libretro/pull/236) |
| SNES | Snes9x | Snes9x |
| SMD/SMS/GG | Genplus-gx | Genesis-Plus-GX-Wide, built after [this PR](https://github.com/libretro/Genesis-Plus-GX-Wide/pull/35) |
| GBx, GBA | mGBA | mGBA |
| NDS | MelonDS | MelonDS |
| Saturn | Saturnus  |  |
| PS1 | Nymashock |  |


To change default cores in BizHawk, use the menu "Config->Preferred Cores". Then restart.


## How can I use this to translate game X?

See the [mini guide](https://github.com/eadmaster/RetroSubs/wiki/RetroSubs-Maker-Guide).

## Why not statically patch the ROM?

Because it's easier and faster with Lua scripting, since you are avoiding most traditional ROM hacking issues, like space limitations, text compression, font replacement, pointers rewriting, etc.

[Long explanation of the differences](https://youtube.com/watch?v=9gXbcYPYpaY)

## Why not using an OCR engine?

Memory hashes are more reliable to match the text/context (see the [discussion here](https://github.com/bquenin/interpreter/issues/136)). 
On the flipside, generating hashes is harder to automate.

## Why not using a text hooker?

While text hooking is a viable alternative for modern titles, it is often not feasible for retro games. [Related project](https://github.com/0xDC00/agent).

## Real hardware support?

Tecnically possible, but it requires a lot of work and extra hardware. See [this discussion for Retroachievements](https://retroachievements.org/forums/topic/21360?comment=171605).
On FPGA boards like the Mister it should be much easier without extra parts.


