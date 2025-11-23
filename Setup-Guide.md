# BizHawk

1. Install the [latest version of BizHawk](https://github.com/TASEmulators/BizHawk/releases)
2. Set "PCEHawk" as the default PCE core, via the menu "Config->Preferred Cores".
3. Download [this repository](https://github.com/eadmaster/RetroSubs/archive/refs/heads/main.zip), and extract it (e.g. into `$HOME/opt/BizHawk/Lua`)
4. Load a ROM in BizHawk with a matching markdown file in the [`RetroSubs`](https://github.com/eadmaster/RetroSubs/tree/main/RetroSubs) dir
5. Load the `RetroSubs.lua` script in BizHawk (menu Tools->Lua Console, then Script->Open Script...).

Or directly from the cmdline:

````
EmuHawk.exe --lua=$HOME/opt/BizHawk/Lua/RetroSubs.lua  AnySupportedRom.ext
````

# RetroArch

[WIP](https://github.com/libretro/RetroArch/issues/6454)