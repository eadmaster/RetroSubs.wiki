# Supported Emulators

## Bizhawk

1. Install a [recent version of Bizhawk](https://github.com/TASEmulators/BizHawk/releases)
2. Download this repository, and extract it (e.g. into `$HOME/opt/BizHawk/Lua`)
3. Load a ROM in BizHawk with a matching CSV file stored in `RetroSubs`
4. Load the `RetroSubs.lua` script in BizHawk (menu Tools->Lua Console, then Script->Open Script..)

Or, directly from the cmdline:

````
EmuHawk.exe --lua=$HOME/opt/BizHawk/Lua/RetroSubs.lua  AnySupportedRom.ext
````

## RetroArch

WIP