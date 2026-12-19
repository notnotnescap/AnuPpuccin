# NeoPpuccin
## A clean, minimal, highly-customizable [Obsidian](https://obsidian.md) theme with 25+ colorschemes

> **Note**: NeoPpuccin is a relatively new project. It will take a couple of weeks for everything to be documented and set up as intended.

> **Note**: Your AnuPpuccin settings are **not** transferred automatically. If you're migrating from AnuPpuccin, use the [settings converter](https://notnotnescap.github.io/NeoPpuccin/tools/settings-converter.html) to convert your exported style settings (or open `tools/settings-converter.html` from this repo directly).

<p align="center"> <img src="assets/gh-preview.webp" alt="Preview"> </p>

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Colorschemes](#colorschemes)
- [Custom palettes](#custom-palettes)
- [Previews](#previews)
- [Integrations](#integrations)
- [Recommended Fonts](#recommended-fonts)
- [Contributions](#contributions)
- [License](#license)

NeoPpuccin is a fork of [AnuPpuccin](https://github.com/AnubisNekhet/AnuPpuccin) that aims to continue its development with bug fixes, new features and more colorschemes. 

NeoPpuccin is a theme for Obsidian designed to be minimalistic, clean and easy on the eyes.

# Features

NeoPpuccin aims to provide a close-to-vanilla Obsidian experience with the Catppuccin colorscheme out of the box, which you can then customize to your liking. Everything below can be toggled on and off using the [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin.

## Colorschemes

<p align="center"> <img src="assets/gh-colorscheme-preview.webp"> </p>

NeoPpuccin ships with 25+ colorschemes, including [Catppuccin](https://catppuccin.com/), Atom, Dracula, Nord, Rosé Pine and more. See the [colorschemes table](#colorschemes-1) for the full list with light/dark mode support.

## Layouts

NeoPpuccin currently supports 3 layout variants: Default, Borders and Cards.

<p align="center"> <img src="assets/gh-layout-preview.webp"> </p>

## Rainbow folders

<p align="center"> <img src="assets/gh-rainbow-preview.webp"> </p>

Add a splash of color to your vault with the rainbow folders setting.

## Alternate tabs

<p align="center"> <img src="assets/gh-preview-tabs.webp"> </p>

Customize your tabs style with the alternate tabs setting.

## Customisable Decorations

<p align="center"> <img src="assets/gh-decorations-preview.webp"> </p>

Bold and italic colors can be toggled on and off and can be customised according to the palette as well.

## Callouts

<p align="center"> <img src="assets/gh-callout-preview.webp"> </p>

## Custom checkboxes & Speech bubbles

<p align="center"> <img src="assets/gh-checkbox-preview.webp"> </p>

When enabled, checkboxes can have more states than just checked and unchecked. The speech bubble states (`- [0]` – `- [9]`) render your checkbox as a colored speech bubble. The following table shows the available states and their syntax:

| Syntax  | Description     |
| ------- | --------------- |
| `- [ ]` | Unchecked       |
| `- [x]` | Checked         |
| `- [>]` | Rescheduled     |
| `- [<]` | Scheduled       |
| `- [!]` | Important       |
| `- [-]` | Cancelled       |
| `- [/]` | In Progress     |
| `- [?]` | Question        |
| `- [*]` | Star            |
| `- [n]` | Note            |
| `- [l]` | Location        |
| `- [i]` | Information     |
| `- [I]` | Idea            |
| `- [S]` | Amount          |
| `- [p]` | Pro             |
| `- [c]` | Con             |
| `- [b]` | Bookmark        |
| `- ["]` | Quote           |
| `- [u]` | Up              |
| `- [d]` | Down            |
| `- [w]` | Win             |
| `- [k]` | Key             |
| `- [f]` | Fire            |
| `- [0]` | Speech bubble 0 |
| `- [1]` | Speech bubble 1 |
| `- [2]` | Speech bubble 2 |
| `- [3]` | Speech bubble 3 |
| `- [4]` | Speech bubble 4 |
| `- [5]` | Speech bubble 5 |
| `- [6]` | Speech bubble 6 |
| `- [7]` | Speech bubble 7 |
| `- [8]` | Speech bubble 8 |
| `- [9]` | Speech bubble 9 |

## Colorful Frame

<p align="center"> <img src="assets/gh-colorful-frames-preview.webp"> </p>

Originally adapted from Kepano's [Minimal](https://github.com/kepano/obsidian-minimal) theme, "colorful frame" adds some pop to your vault by displaying your accent color around the edges of the editor and preview panes. The accent color can be changed in the style settings.

## Simplified markdown embeds

Markdown embeds have an alternate styling with an animated variant which can be toggled globally using style settings or individually using alt names for embeds, for example: `![[embed|alt-name]]`

| Embed style | Alt name |
| ----------- | -------- |
| Seamless    | seamless |

## Custom CSS Classes

Inserting these css classes into your note frontmatter will style your notes individually.

| CSS Class                   | Function                                                      |
| --------------------------- | ------------------------------------------------------------- |
| `heading-normal-toggle`     | Disables color in headings                                    |
| `decorations-normal-toggle` | Disables color in text decorations like **bold** and _italic_ |
| `hide-metadata`             | Hides metadata                                                |


# Installation
## Normal installation
1. Open Obsidian and go to Settings → Appearance → Themes → Manage.
2. Search for NeoPpuccin and click Install.

Recommended: Install the [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin to customize the theme.
1. Open Obsidian and go to Settings → Community plugins → Browse.
2. Search for Style Settings and click Install, then enable the plugin.
3. Under community plugins, click Style Settings → Open Style Settings and customize the theme to your liking.

## Github repo clone
You can also install NeoPpuccin by cloning the github repo directly into your theme folder. This is recommended if you want to contribute to the theme or if you want to use the latest development version of the theme.
Go to your theme folder (`.obsidian/themes`) and run:
```sh
git clone git@github.com:notnotnescap/NeoPpuccin.git
```
The theme folder must be named `NeoPpuccin` (matching `manifest.json`) for Obsidian to pick it up.

To compile the theme from source, you will need to have [Sass](https://sass-lang.com/install) installed. Then run `sass src/base.scss theme.css`, or simply `make` in the root folder, to regenerate `theme.css`.

## Colorschemes 

The theme supports the colorschemes listed below.

| Theme | Light Mode | Dark Mode | Extra Notes |
| --- | --- | --- | --- |
| AMOLED Dark | No | Yes | Custom colorscheme |
| [Atom](https://github.com/kognise/obsidian-atom) | Yes | Yes | Accent value is hardcoded into the theme. |
| [Biscuit](https://github.com/Biscuit-Colorscheme/biscuit) | Yes | Yes | - |
| [Catppuccin](https://github.com/catppuccin/catppuccin) | Yes | Yes | There are 4 variants of the dark theme, namely: Frappe, Macchiato, Mocha and Mocha Old.<br>The light theme is called Latte. |
| Coffee | No | Yes | Custom colorscheme |
| Dark (Generic) | No | Yes | Custom colorscheme |
| [Dracula](https://github.com/dracula/dracula-theme) | No | Yes | - |
| [Everforest](https://github.com/sainnhe/everforest) | Yes | Yes | - |
| [Flexoki](https://github.com/kepano/flexoki) | No | Yes | - |
| [Gruvbox](https://github.com/morhetz/gruvbox) | Yes | Yes | - |
| [Kanagawa](https://github.com/rebelot/kanagawa.nvim) | No | Yes | - |
| Luminescence | Yes | No | Custom colorscheme |
| Material Gruvbox | No | Yes | Custom colorscheme |
| Material Mint | Yes | Yes | Custom colorscheme |
| [Nord](https://github.com/arcticicestudio/nord) | Yes | Yes | A custom darker variant of the dark theme is included as well.<br>Accent value is hardcoded into the theme. |
| Notion | Yes | Yes | - |
| [Rosé Pine](https://github.com/rose-pine/rose-pine-theme) | Yes | Yes | - |
| [Rosebox](https://github.com/KraXen72/rosebox) | No | Yes | Accent value is hardcoded into the theme. |
| [Royal Velvet](https://github.com/caro401/royal-velvet) | No | Yes | - |
| Sandy Beaches | Yes | No | Provided by [melnhh](https://github.com/melnhh) |
| [Solarized](https://github.com/altercation/solarized) | Yes | Yes | - |
| [thorns](https://codeberg.org/rini/thorns) | No | Yes | - |
| [Tokyo Night](https://github.com/folke/tokyonight.nvim) | No | Yes | - |

## Custom palettes

You can define your own color scheme as a standalone CSS snippet, with no theme editing required and a palette that survives theme updates.

### Using the Custom Snippet slot (recommended)

The theme ships with a single reserved slot, shown as **Custom Snippet** in the Style Settings dropdown (class `ctp-custom`). Install a palette snippet, select **Custom Snippet** from **Style Settings → Colors → Dark Theme / Light Theme**, and enable the snippet under Settings → Appearance → CSS snippets.

Start from the [palette template](palettes/template.css). A dark palette looks like this:

```css
.theme-dark.ctp-custom,
.ctp-custom .themed-color-wrapper > .theme-dark {
  --ctp-ext-rosewater: 245, 224, 220;
  --ctp-ext-flamingo: 242, 205, 205;
  /* ... all 26 colors ... */
}
```

Notes:
- Colors are comma-separated `r, g, b` triplets (no `rgb()` wrapper).
- Keep **both** selectors — the second one makes Style Settings' themed color pickers show your palette.
- Use `.theme-light.ctp-custom` instead (or in addition) for a light palette.
- If you install several palettes, only enable one snippet at a time — they all target the same `ctp-custom` class.
- If **Custom Snippet** is selected but no snippet defines it, the theme falls back to the default palette.

### Self-contained palettes

Alternatively, a palette can carry its own Style Settings toggle, so it works without the slots:

```css
/* @settings
name: My Palette
id: my-palette-settings
settings:
-
    id: my-palette-toggle
    title: Enable My Palette
    type: class-toggle
    default: false
*/

.theme-dark.ctp-my-palette,
.ctp-my-palette .themed-color-wrapper > .theme-dark {
  --ctp-ext-rosewater: 245, 224, 220;
  /* ... all 26 colors ... */
}
```

Enable the toggle from Style Settings. Palettes enabled this way override the dropdown selection, and if several are enabled at once the last one loaded wins.

### Precedence

Style Settings color overrides (`--ctp-custom-*`) take precedence over palette colors (`--ctp-ext-*`), which take precedence over the theme's defaults.

<details>
<summary><h2>Previews</h2></summary>

<details>
<summary><h4>Atom</h4></summary>
<img src="assets/colorschemes/atom-light.webp"/>
<img src="assets/colorschemes/atom-dark.webp"/>
</details>
<details>
<summary><h4>Catppuccin</h4></summary>
<h4 align="center">Latte</h4>
<img src="assets/colorschemes/catppuccin-latte.webp"/>
<h4 align="center">Frappe</h4>
<img src="assets/colorschemes/catppuccin-frappe.webp"/>
<h4 align="center">Macchiato</h4>
<img src="assets/colorschemes/catppuccin-macchiato.webp"/>
<h4 align="center">Mocha</h4>
<img src="assets/colorschemes/catppuccin-mocha.webp"/>
<h4 align="center">Mocha Old</h4>
<img src="assets/colorschemes/catppuccin-mocha-old.webp"/>
</details>
<details>
<summary><h4>Generic</h4></summary>
<h4 align="center">Dark</h4>
<img src="assets/colorschemes/generic-dark.webp"/>
<h4 align="center">AMOLED Dark</h4>
<img src="assets/colorschemes/amoled-dark.webp"/>
</details>
<details>
<summary><h4>Coffee</h4></summary>
<img src="assets/colorschemes/coffee-dark.webp"/>
</details>
<details>
<summary><h4>Biscuit</h4></summary>
<img src="assets/colorschemes/biscuit-dark.webp"/>
</details>
<details>
<summary><h4>Everforest</h4></summary>
<img src="assets/colorschemes/everforest-light.webp"/>
<img src="assets/colorschemes/everforest-dark.webp"/>
</details>
<details>
<summary><h4>Flexoki</h4></summary>
<img src="assets/colorschemes/flexoki-dark.webp"/>
</details>
<details>
<summary><h4>Dracula</h4></summary>
<img src="assets/colorschemes/dracula-dark.webp"/>
</details>
<details>
<summary><h4>Gruvbox</h4></summary>
<img src="assets/colorschemes/gruvbox-light.webp"/>
<img src="assets/colorschemes/gruvbox-dark.webp"/>
</details>
<details>
<summary><h4>Nord</h4></summary>
<h4 align="center">Nord Light</h4>
<img src="assets/colorschemes/nord-light.webp"/>
<h4 align="center">Nord Dark</h4>
<img src="assets/colorschemes/nord-dark.webp"/>
<h4 align="center">Nord Darker (Custom Palette)</h4>
<img src="assets/colorschemes/nord-darker.webp"/>
</details>
<details>
<summary><h4>Notion</h4></summary>
<img src="assets/colorschemes/notion-light.webp"/>
<img src="assets/colorschemes/notion-dark.webp"/>
</details>
<details>
<summary><h4>Kanagawa</h4></summary>
<img src="assets/colorschemes/kanagawa-dark.webp"/>
</details>
<details>
<summary><h4>Luminescence</h4></summary>
<img src="assets/colorschemes/luminescence-light.webp"/>
</details>
<details>
<summary><h4>Material Gruvbox</h4></summary>
<img src="assets/colorschemes/material-gruvbox-dark.webp"/>
</details>
<details>
<summary><h4>Material Mint</h4></summary>
<h4 align="center">Light</h4>
<img src="assets/colorschemes/material-mint-light.webp"/>
<h4 align="center">Dark</h4>
<img src="assets/colorschemes/material-mint-dark.webp"/>
</details>
<details>
<summary><h4>Rosebox</h4></summary>
<img src="assets/colorschemes/rosebox-dark.webp"/>
</details>
<details>
<summary><h4>Rosé Pine</h4></summary>
<h4 align="center">Rosé Pine Dawn</h4>
<img src="assets/colorschemes/rosepine-light.webp"/>
<h4 align="center">Rosé Pine</h4>
<img src="assets/colorschemes/rosepine-dark.webp"/>
</details>
<details>
<summary><h4>Royal Velvet</h4></summary>
<img src="assets/colorschemes/royal-velvet.webp"/>
</details>
<details>
<summary><h4>Sandy Beaches</h4></summary>
<img src="assets/colorschemes/sandy-beaches-light.webp"/>
</details>
<details>
<summary><h4>Solarized</h4></summary>
<img src="assets/colorschemes/solarized-light.webp"/>
<img src="assets/colorschemes/solarized-dark.webp"/>
</details>
<details>
<summary><h4>thorns</h4></summary>
<img src="assets/colorschemes/thorns-dark.webp"/>
</details>
<details>
<summary><h4>Tokyo Night</h4></summary>
<img src="assets/colorschemes/tokyo-night-dark.webp"/>
</details>
</details>

# Integrations

- Excalidraw
- Kanban
- Style Settings

## Minimal Features

NeoPpuccin includes Minimal's [Cards](https://github.com/kepano/obsidian-minimal/blob/master/src/scss/features/cards.scss) snippet, used under its MIT license with full style settings support. You can support Kepano [here](https://www.buymeacoffee.com/kepano).

# Recommended Fonts

- **Interface**: [Overpass](https://fonts.google.com/specimen/Overpass)
- **Text**: [Rubik](https://fonts.google.com/specimen/Rubik)
- **Headings**: [Noto Serif](https://fonts.google.com/noto/specimen/Noto+Serif)


# Contributions

As mentioned at the top, NeoPpuccin is a fork of AnuPpuccin maintained by [AnubisNekhet](https://github.com/AnubisNekhet). You may see the [github page](https://github.com/AnubisNekhet/AnuPpuccin) to see the original theme and its contributors. If you want to contribute to NeoPpuccin, please submit a pull request or open an issue on this repository.

## If you like this theme
You can support me directly on [my Ko-Fi page](https://ko-fi.com/erd). You can also support AnubisNekhet, the original author of AnuPpuccin, on his [Buy Me a Coffee page](https://www.buymeacoffee.com/anubisnekhet).

# License

NeoPpuccin is licensed under the GPL-3.0 license which allows you to modify the code freely, however the Copyright and license notices must be preserved in your CSS. If you redistribute a part of the code, please credit the theme in your CSS file.
