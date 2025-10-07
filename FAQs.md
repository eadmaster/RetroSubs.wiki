## Retrosub is not loaded/found
Try to copy the `.retrosub` file next to the associated ROM/cue file, and rename so it matches the filename.
e.g.: `Momotarou Katsugeki (Japan).pce` -> `Momotarou Katsugeki (Japan).retrosub`

## Text looks too small or pixelated on Linux
Well-known issue with Bizhawk, [workaround here](https://github.com/TASEmulators/BizHawk/issues/1430#issuecomment-3261926302).

## Text stuck onscreen, or not appearing after a savestate load
Solution: reload the lua script.	

<!--
## Can be used on real hardware?

Possibly with some modding, yes, but it depends on the machine hardware capabilities (unlikely on 8-bit and 16-bit systems).
To investigate https://github.com/C0mposer/C-Game-Modding-Utility
--!