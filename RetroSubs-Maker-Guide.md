# General procedure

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


# Adding text to an incomplete retrosub

1. Load the [RetroSub Maker script](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs_maker.lua) in BizHawk, then reach a point with untranslated lines. Save a state.

2. Paste the translated text, and try rendering it. Add `<br>` newlines if necessary and append to the retrosub file:

<img alt="RetroSubs_maker_guide" src="https://github.com/user-attachments/assets/1f13a622-35d9-46be-85e7-925ffd4665fc" />

3. Repeat the process to add more lines. When done with the new translated section, load the savestate, reload the [RetroSub script](https://github.com/eadmaster/RetroSubs/blob/main/RetroSubs.lua) and test it.

<img alt="RetroSubs_maker_guide2" src="https://github.com/user-attachments/assets/2353fdf3-8fe7-4272-96ed-24c1d1fa88f6" />

4. if more corrections are necessary, open the `.retrosub` file with a text editor. After saving your changes, reload the RetroSub script in BizHawk to test each correction in real-time.

> [!TIP]
> If there are duplicated hashes, you may need to change the hashed memory offset and regenerate the affected lines. (Use Mesen Tile Viewer to find the correct offsets)