colums: `region,start,len,hash,x_pos,y_pos,width_box,height_box,fg_color,bg_color,text`

- `region` (string, **required**) : name of the memory region to hash (game-dependent, look in the tile viewer)
- `start` (hex string, **required**) : start address of the memory region to hash (game-dependent, look in the tile viewer)
- `len` (hex string, **required**) : length of the memory region to hash (game-dependent, look in the tile viewer)
- `hash` (hex string, **required**) : SHA-1 hash of the memory region associated with the text  (obtained from the Bizhawk Lua console while running the script)
- `x_pos` (int, optional) : X coords of rendered text position
- `y_pos` (int, optional) : Y coords of rendered text position
- `width_box` (int, optional) : width of the rendered text box (default to 0 = invisible if missing)
- `height_box` (int, optional) : height of the rendered text box (default to 0 = invisible if missing)
- `fg_color` (hex string, optional, format AARRGGBB) : foreground color (default to `FF000000` = black if missing)
- `bg_color` (hex string, optional, format AARRGGBB) : background color (default to `FFFFFFFF` = white if missing)
- `text` (string, **required**) : text to render. Can contain newlines escapes (`\n`). Other formatting tags are currently not supported.

> [!TIP]
> Look in the [Tile Viewer in Mesen2](https://i.imgur.com/FPfOjTT.png) to easily find the memory region to hash (usually the one where text is rendered).
> To speedup the lua script, try to reuse the same `(region, start, len)` tuple in multiple lines.

