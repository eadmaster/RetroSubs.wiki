colums: `region,start,len,hash,x_pos,y_pos,width_box,height_box,fg_color,bg_color,text`

- `region` (required) : name of memory region to hash (game-dependent, look in the tile viewer)
- `start` (required) : start of memory region to hash (game-dependent, look in the tile viewer)
- `len` (required) : length of memory region to hash (game-dependent, look in the tile viewer)
- `hash` (required) : SHA-1 hash of memory region (obtained while running the script in the Lua console)
- `x_pos` (optional) : X coords of rendered text position
- `y_pos` (optional) : Y coords of rendered text position
- `width_box` (optional) : width of the rendered text box (default to 0 = invisible if missing)
- `height_box` (optional) : height of the rendered text box (default to 0 = invisible if missing)
- `fg_color` (optional) : foreground color (default to `FF000000` = black if missing)
- `fg_color` (optional) : background color (default to `FFFFFFFF` = white if missing)
- `text` (required) : text to render. Can contain newlines. Formatting tags are currently not supported.

> [!TIP]
> Look in the [Tile Viewer in Mesen2](https://i.imgur.com/FPfOjTT.png) to easily find the memory region to hash (usually the one where text is rendered).
> To speedup the lua script, try to reuse the same `(region, start, len)` tuple in all the lines.

