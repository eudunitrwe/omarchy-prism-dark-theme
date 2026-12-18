# Prism Dark

An Omarchy theme whose colors change to match the wallpaper.

![Prism Dark with its four crystal wallpapers: the accent turns violet, mint, blue and peach to match each one](preview.png)

It ships with four wallpapers of its own, the same crystal in four colors:
`prism-dark-1-crystal` (violet), `2-emerald` (mint), `3-azure` (blue) and
`4-ember` (peach), each named for the accent it gives the theme. With the tools
below it also has
every wallpaper from Omarchy's own themes. Each one gets its own palette,
always built the same way: a dark navy background, the same lightness steps, and
the same terminal colors. The wallpaper sets the tint of the backgrounds and the
text, and the accent color, which comes from its most vivid hue. Near-grey
wallpapers keep the default navy and blue. Every palette passes Omarchy's
contrast checks.

The recoloring is done by
[Prism Dark tools](https://github.com/eudunitrwe/omarchy-prism-dark-tools), a
separate repo: when you change the wallpaper, its service applies the new
wallpaper's palette, and terminals, window borders, the bar and the other apps
change color with it. Without the tools, the theme is a fixed palette.

## Install

```bash
omarchy theme install https://github.com/eudunitrwe/omarchy-prism-dark-theme
```

This installs the theme and switches to it. `omarchy theme install` deletes
`~/.config/omarchy/themes/prism-dark` if it already exists, before cloning.

To have the colors follow the wallpaper, and to get the wallpapers of
Omarchy's own themes, install
[Prism Dark tools](https://github.com/eudunitrwe/omarchy-prism-dark-tools) as
its README describes.

## Files

- `palettes/` holds the built palettes, one for each wallpaper.
- `colors.toml` holds the current wallpaper's palette. The tools rewrite it on
  every wallpaper change.
- `backgrounds/prism-dark-*` are the theme's own wallpapers.
