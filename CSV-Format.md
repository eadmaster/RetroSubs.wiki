colums: `region,start,len,hash,x_pos,y_pos,width_box,height_box,fg_color,bg_color,text`

- `region` (required, string) : name of memory region to hash (game-dependent, look in the tile viewer)
- `start` (required, hex value) : start address of memory region to hash (game-dependent, look in the tile viewer)
- `len` (required, hex value) : length of memory region to hash (game-dependent, look in the tile viewer)
- `hash` (required, hex value) : SHA-1 hash of memory region (obtained while running the script in the Lua console)
- `x_pos` (optional, int) : X coords of rendered text position
- `y_pos` (optional, int) : Y coords of rendered text position
- `width_box` (optional, int) : width of the rendered text box (default to 0 = invisible if missing)
- `height_box` (optional, int) : height of the rendered text box (default to 0 = invisible if missing)
- `fg_color` (optional, int, format AARRGGBB) : foreground color (default to `FF000000` = black if missing)
- `fg_color` (optional, int, format AARRGGBB) : background color (default to `FFFFFFFF` = white if missing)
- `text` (required, string) : text to render. Can contain newlines escapes (`\n`). Other formatting tags are currently not supported.

> [!TIP]
> Look in the [Tile Viewer in Mesen2](https://i.imgur.com/FPfOjTT.png) to easily find the memory region to hash (usually the one where text is rendered).
> To speedup the lua script, try to reuse the same `(region, start, len)` tuple in all the lines.

