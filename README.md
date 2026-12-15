# Prism Dark

An Omarchy theme whose colors change to match the wallpaper.

![Prism Dark with its four crystal wallpapers: the accent turns violet, mint, blue and peach to match each one](preview.jpg)

It ships with four wallpapers of its own, the same crystal in four colors:
`prism-dark-1-crystal` (violet), `2-emerald` (mint), `3-azure` (blue) and
`4-ember` (peach), each named for the accent it gives the theme. It also has
every wallpaper from Omarchy's own themes. Each one gets its own palette,
always built the same way: a dark navy background, the same lightness steps, and
the same terminal colors. The wallpaper sets the tint of the backgrounds and the
text, and the accent color, which comes from its most vivid hue. Near-grey
wallpapers keep the default navy and blue. Every palette passes Omarchy's
contrast checks.

When you change the wallpaper with the keyboard shortcut or the picker,
`prism-dark.service` applies the new wallpaper's palette. Terminals, window
borders, the bar and the other apps change color with it. The intros play the
same way as in the original themes, and the looping animations show up as
separate wallpapers whose names end in `-live`.

## Install

```bash
omarchy theme install https://github.com/eudunitrwe/omarchy-prism-dark-theme && ~/.config/omarchy/themes/prism-dark/bin/setup
```

The first part installs the theme and switches to it. Then `setup` copies the
wallpapers from the themes in `/usr/share/omarchy/themes`, which the repo
doesn't include because other artists made them. The repo only includes its own
wallpapers. It also builds any missing
palettes and starts the watcher. The watcher needs `inotify-tools`.

`omarchy theme install` deletes `~/.config/omarchy/themes/prism-dark` if it
already exists, before cloning.

## Your own wallpapers

Put them in `~/.config/omarchy/backgrounds/prism-dark/`. A wallpaper without a
palette gets one the first time you switch to it. To build them all ahead of
time, run `bin/build-palettes`.

## Files

- `bin/palette <image-or-video> [out.toml]` builds one palette.
- `bin/build-palettes [--force]` builds the palettes for every wallpaper.
- `bin/watch` and `bin/apply` are run by the service.
- `palettes/` holds the built palettes, one for each wallpaper.
- `colors.toml` holds the current wallpaper's palette. It is rewritten on every
  wallpaper change.
