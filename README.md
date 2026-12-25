# Provence Dark

A dark theme for Omarchy inspired by moonlit lavender fields and the warm glow of village windows in Provence. Midnight blue backgrounds and pale lilac text pair with lavender accents, olive greens and soft amber.

![Provence Dark on Omarchy with Neovim and Fastfetch](preview.png)

## Installation

```sh
omarchy theme install https://github.com/Morganczech/omarchy-provence-dark-theme
```

For the light version, see [Provence Light](https://github.com/Morganczech/omarchy-provence-light-theme).

### Local installation

Run these commands from the repository root.

```sh
theme="$HOME/.config/omarchy/themes/provence-dark"
mkdir -p "$theme"
cp -R colors.toml backgrounds preview.png "$theme/"
omarchy theme set "Provence Dark"
```

## Wallpapers

The theme opens on **Lavender Fields**. Run `omarchy theme bg next` to switch to **Provence Village**. Both wallpapers are 2720 × 1530.

## Palette

| Role | Color |
| --- | --- |
| Background | `#171B2E` |
| Foreground | `#E8E4F0` |
| Accent | `#B39AD6` |
| Selection | `#443956` |
| Green | `#99AE83` |
| Orange | `#DB9075` |
| Blue | `#83A9D5` |

## License

The Provence Dark theme configuration (`colors.toml`) is distributed under the [MIT License](LICENSE).

## Wallpaper credits

**Lavender Fields** and **Provence Village** were generated with Google's AI image tools. The theme's MIT license excludes the artwork in `backgrounds/`, including its appearance in `preview.png`.
