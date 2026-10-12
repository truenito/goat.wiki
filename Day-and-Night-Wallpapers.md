# Day and Night Wallpapers

Wallpapers live in `theme/wallpapers/` and pair by name: `name.jpg` is the day
image and `name-night.jpg` its night twin. Add a pair and run
`omarchy theme set goat`.

A small daemon (`daynight/daynight`, started at login) looks up sunrise and
sunset each day and swaps the wallpaper at dawn and dusk. The location comes
from your Omarchy weather setting, or a guess from your IP address, and is
never saved.

It only acts while goat is the active theme, and leaves any wallpaper without
a twin alone, so a wallpaper you pick yourself stays put.

Log: `~/.local/state/omarchy/goat-daynight.log`
