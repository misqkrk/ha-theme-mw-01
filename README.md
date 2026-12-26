# mw_01 - dark theme for Home Assistant

**English** | [Polski](README.pl.md)

A calm, near-black theme with a beige accent, flat semi-transparent cards and a soft colored glow in the background.

![Preview of the mw_01 theme](docs/preview.png)

*The preview is an illustration built from the theme's own colors. Your dashboard will look different depending on the cards you use.*

## Features

- Near-black background, light gray text and one beige accent
- Muted state colors, so warnings and active devices stand out without glaring
- Consistent menus, dialogs, forms, tables, switches and code editors, not only dashboard cards
- Matching styles for [Mushroom](https://github.com/piitaya/lovelace-mushroom) and [Bubble Card](https://github.com/Clooos/Bubble-Card)
- Optional glass blur, hover and sidebar gradient with [card-mod](https://github.com/thomasloven/lovelace-card-mod)

## Requirements

- Home Assistant. Developed and used on 2026.12; older versions are not tested.
- **Dark mode.** The theme defines only a dark variant.
- Optional: card-mod for the extra effects. Everything else works without it.

## Installation

### 1. Enable themes

Make sure `configuration.yaml` contains this, then restart Home Assistant if you had to add it:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### 2. Add the theme

#### Marketplace or HACS (recommended)

[![Open your Home Assistant instance and open this theme in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=misqkrk&repository=ha-theme-mw-01&category=theme)

Click the button, confirm adding the repository and install the theme. The button opens the Marketplace on Home Assistant 2026.11 or newer, and HACS on older versions. The Marketplace needs a connected GitHub account to add a repository that is not in its catalog.

If the button does not work:

- **Marketplace (2026.11 or newer):** go to **Settings > Marketplace > Add from link**, paste the address below and install the theme.
- **HACS (2026.10 or older):** open **HACS > three-dot menu > Custom repositories**, paste the address, choose the type **Theme**, then download **mw_01**.

```text
https://github.com/misqkrk/ha-theme-mw-01
```

#### Manual

Copy [`themes/mw_01.yaml`](themes/mw_01.yaml) to `/config/themes/mw_01/mw_01.yaml`.

### 3. Turn it on

1. Run the `frontend.reload_themes` action, or restart Home Assistant.
2. Open your user profile and select the **mw_01** theme.
3. Set the mode to **Dark**.

## Optional extras

### Manrope font

The theme uses [Manrope](https://fonts.google.com/specimen/Manrope) when it is available and falls back to Inter or your system font. To load it, add a dashboard resource of type **Stylesheet**:

```text
https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap
```

A dashboard resource works only on dashboards. To use the font everywhere, including Settings, load it as a frontend module instead:

1. Create `/config/www/mw-theme/mw-font.js`:

```js
const href = "https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap";
if (!document.querySelector(`link[href="${href}"]`)) {
  const link = document.createElement("link");
  link.rel = "stylesheet";
  link.href = href;
  document.head.append(link);
}
```

2. Add it to `configuration.yaml`, keeping any modules you already have, and restart Home Assistant:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /local/mw-theme/mw-font.js
```

Both methods load the font from Google's servers.

### card-mod effects

Install card-mod to get the glass blur, card hover, rounded alerts, uppercase section headings, and the sidebar gradient and font. To style the sidebar as well as dashboards, load card-mod as a frontend module and restart Home Assistant:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /hacsfiles/lovelace-card-mod/card-mod.js
```

The path can differ depending on how you installed card-mod.

## Customization

Most colors come from a few variables in the **Palette** section at the top of the theme file:

| Variable | Default | What it changes |
| --- | --- | --- |
| `mw-accent` | `#c9a98a` | Accent: active icons, switches, buttons |
| `mw-accent-rgb` | `201, 169, 138` | The same accent as RGB, used for transparent shades |
| `mw-bg` | `#050505` | Main background, sidebar and header |
| `mw-surface` | `#141416` | Dialogs, tables and other surfaces |
| `mw-text` | `#e4e4e7` | Main text |
| `mw-text-2` | `#a6a6ab` | Secondary text |
| `mw-glass` | `rgba(22, 22, 25, 0.62)` | Semi-transparent card background |
| `mw-backdrop` | gradient | Background glow |
| `mw-radius` | `12px` | Card, menu and alert corner radius |
| `mw-radius-xs`, `-s`, `-m`, `-l` | `6px`, `8px`, `10px`, `16px` | Corner radius of tooltips, controls, badges and dialogs |
| `mw-font` | Manrope, Inter, system | Font |

Always change `mw-accent` and `mw-accent-rgb` together. For a full recolor, also update the `ha-color-primary-*` shades.

An update overwrites the file, so keep a copy of your changes.

## Troubleshooting

- **White or light fields:** the mode is not set to **Dark** in your user profile.
- **No blur or hover effect:** card-mod is missing or not loaded.
- **Sidebar has no gradient:** load card-mod through `extra_module_url`, as shown above.
- **Changes are not visible:** run `frontend.reload_themes` and hard refresh the browser.

## License

[MIT](LICENSE). See the [changelog](CHANGELOG.md) for release notes.
