# Tokyo Prism

An Omarchy theme with Tokyo Night's colors that change to match the wallpaper.

It has every wallpaper from Omarchy's own themes, Tokyo Night's first. Each one
gets its own palette, built the same way as Tokyo Night: a dark navy background,
the same lightness steps, and Tokyo Night's terminal colors. The wallpaper sets
the tint of the backgrounds and the text, and the accent color, which comes from
its most vivid hue. Near-grey wallpapers keep Tokyo Night's own colors. Every
palette passes Omarchy's contrast checks.

When you change the wallpaper with the keyboard shortcut or the picker,
`tokyo-prism.service` applies the new wallpaper's palette. Terminals, window
borders, the bar and the other apps change color with it. The intros play the
same way as in the original themes, and the looping animations show up as
separate wallpapers whose names end in `-live`.

## Install

```bash
omarchy theme install https://github.com/eudunitrwe/omarchy-tokyo-prism-theme
~/.config/omarchy/themes/tokyo-prism/bin/setup
```

`setup` copies the wallpapers from the themes in `/usr/share/omarchy/themes`.
The repo doesn't include them, because other artists made them. Then `setup`
builds any missing palettes and starts the watcher. The watcher needs
`inotify-tools`.

`omarchy theme install` deletes `~/.config/omarchy/themes/tokyo-prism` if it
already exists, before cloning.

## Your own wallpapers

Put them in `~/.config/omarchy/backgrounds/tokyo-prism/`. A wallpaper without a
palette gets one the first time you switch to it. To build them all ahead of
time, run `bin/build-palettes`.

## Files

- `bin/palette <image-or-video> [out.toml]` builds one palette.
- `bin/build-palettes [--force]` builds the palettes for every wallpaper.
- `bin/watch` and `bin/apply` are run by the service.
- `palettes/` holds the built palettes, one for each wallpaper.
- `colors.toml` holds the current wallpaper's palette. It is rewritten on every
  wallpaper change.
