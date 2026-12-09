# Night City Neon

A Cyberpunk 2077-inspired theme for Omarchy: a near-black desktop, the game's
neon yellow, cyan, magenta, red and green, seven pixel-art night wallpapers
(3840×2160) and a matching three-second intro for each.

## Install

```bash
omarchy theme install https://github.com/A1z3n/omarchy-night-city-neon-theme
```

The theme installs as **Night City Neon** and is applied right away. Switch
backgrounds with `omarchy theme bg next` or `omarchy theme bg switcher`; the
matching intro plays on every change.

To remove it: `omarchy theme remove night-city-neon`.

## Contents

```
colors.toml                  the neon palette
backgrounds/1.jpg … 7.jpg    3840×2160 wallpapers
backgrounds/intros/*.mp4     one 1920×1080 intro per wallpaper
```

There are no `loops/`: the wallpapers are still, so OWE never starts a moving
background loop on its own.

## Palette

| | |
|---|---|
| accent / yellow | `#FCEE0A` |
| background | `#0A0A0F` |
| foreground | `#F2F2F2` |
| red | `#FF003C` |
| cyan | `#00F0FF` |
| magenta | `#FF00A0` |
| green | `#00FF9F` |
| blue | `#00A3FF` |
| orange | `#FF8A00` |

## Add the animation and bar spectrum

The optional addons — the audio-reactive wallpaper aura and the five-bar
spectrum next to the playing track — live in a separate plugin:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/A1z3n/omarchy-night-city-neon-addons/main/install.sh)
```

or step by step:

```bash
omarchy plugin add https://github.com/A1z3n/omarchy-night-city-neon-addons --enable --yes
omarchy bar move alexey.night-city-neon --after omarchy.media
omarchy restart shell
```

## Rights

The palette and this text are MIT (see `LICENSE`). The wallpapers and intros
are third-party artwork and are not covered by that license; see `NOTICE`.
