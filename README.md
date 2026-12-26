# Cinnamon Theme Builder — Starter Template

A modular SCSS starter template for **Cinnamon** desktop themes, built with the global [`ctb`](https://www.npmjs.com/package/cinnamon-theme-builder) (`cinnamon-theme-builder`) CLI. Define a small set of color and geometry tokens in a variant file, run one command, and generate a complete, ready-to-install Cinnamon + GTK + Metacity theme with zipped releases.

## Features

- **Modular SCSS architecture**: Cinnamon styles are split into focused partials (`_common`, `_menu`, `_panel`, `_calendar`, `_notifications`, `_dialogs`, `_overview`, `_sound`).
- **Two-tier token system** (`src/_colors.scss`):
  - **Layer 1 (Core palette)**: ~14 core tokens (`$bg*`, `$fg`, `$on-accent`, `$accent`, semantic status colors, border radii) that define a theme's identity.
  - **Layer 2 (Semantic & component tokens)**: Derived automatically via Dart Sass (`color.change` / `color.mix`). Hover and active overlays derive from `$fg`, so **dark and light themes** adapt automatically without duplicating CSS rules. Every derived token uses `!default` for fine-grained overrides.
- **Root metadata config (`theme.json`)**: Configure `index.theme` fields (`Name`, `Comment`, `ButtonLayout`, optional `IconTheme`/`CursorTheme`) globally or per variant outside `src/`.
- **Complete metatheme & release zips**: Builds `cinnamon/`, `gtk-2.0/`, `gtk-3.0/`, `gtk-4.0/`, `metacity-1/`, `index.theme`, dynamic `thumbnail.png` previews, plus zipped packages inside `dist/release/`.
- **Live preview workflow**: `ctb dev` symlinks the built theme into `~/.themes/`, applies it via `gsettings`, watches `src/` and `theme.json` for changes, and cleans up on `Ctrl+C`.

---

## Quick Start

**Prerequisites:** Node.js 18+ and the global `ctb` CLI (`npm install -g cinnamon-theme-builder`).

```bash
# 1. Scaffold a new theme project from this template
ctb init my-cinnamon-theme
cd my-cinnamon-theme

# 2. Build all variants into dist/ and release zips into dist/release/
ctb build

# 3. Live-test a variant (symlink + watch + auto-reload; Ctrl+C to restore)
ctb dev plain-dark
```

---

## Commands

| Command | Description |
| --- | --- |
| `ctb init [dir]` | Download this starter template into `[dir]` |
| `ctb build` | Build all variants in `src/variants/` into `dist/<variant>/` and zip into `dist/release/` |
| `ctb build <variant>` | Build one or more specific variants (e.g. `ctb build plain-dark plain-light`) |
| `ctb build --no-zip` | Build themes without generating `.zip` files in `dist/release/` |
| `ctb dev <variant>` | Live-test a variant: build, symlink to `~/.themes/`, apply, watch `src/` & `theme.json`, clean up on `Ctrl+C` |
| `ctb clean` | Remove the `dist/` directory |

Pass `--no-apply` to `ctb dev` to skip automatic `gsettings` theme switching.

---

## Project Structure

```text
my-cinnamon-theme/
├── theme.json                      # Theme metadata & per-variant index.theme config
├── src/
│   ├── _colors.scss                # Core palette + derived semantic tokens (!default)
│   ├── _common.scss                # Stage, buttons, entries, scrollbars, sliders, checks, tooltip
│   ├── _menu.scss                  # Popup menus, submenus & Application Menu
│   ├── _panel.scss                 # Panel, window list, grouped window list, launchers, applets
│   ├── _overview.scss              # Expo, workspace overview, Alt-Tab switcher & desklets
│   ├── _dialogs.scss               # Modal, Run, Mount/Process dialogs, About, LookingGlass, Keyboard
│   ├── _calendar.scss              # Calendar & events applet
│   ├── _notifications.scss         # Notifications, OSD & notification applet
│   ├── _sound.scss                 # Sound applet & media player
│   ├── _cinnamon.scss              # Entrypoint aggregating all partials in cascade order
│   ├── assets/                     # Cinnamon SVG templates
│   ├── templates/                  # GTK 2/3/4 and Metacity templates recolored during build
│   └── variants/                   # Theme presets
│       ├── plain-dark.scss         # Neutral dark starter theme
│       └── plain-light.scss        # Neutral light starter theme
└── dist/                           # Generated themes & release zips (git-ignored)
    ├── <variant>/                  # Unpacked Cinnamon/GTK/Metacity theme
    └── release/                    # Zipped releases (<variant>.zip + <name>-all.zip)
```

### Build Output (`dist/<variant>/`)

```text
dist/plain-dark/
├── index.theme
├── cinnamon/
│   ├── cinnamon.css
│   ├── thumbnail.png
│   └── assets/*.svg
├── gtk-2.0/
│   ├── gtkrc, main.rc, apps.rc, hacks.rc
│   └── assets/
├── gtk-3.0/
│   ├── gtk.css, gtk-dark.css, thumbnail.png
│   └── assets/
├── gtk-4.0/
│   ├── gtk.css, gtk-dark.css, thumbnail.png
│   └── assets/
└── metacity-1/
    ├── metacity-theme-1/2/3.xml, thumbnail.png
    └── assets/*.svg
```

---

## Included Variants

| Variant | Style | Description |
| --- | --- | --- |
| `plain-dark` | Dark | Clean neutral charcoal palette with crisp blue accent — ideal dark starter |
| `plain-light` | Light | Clean neutral white/gray palette with crisp blue accent — ideal light starter |

---

## Installing a Theme Permanently

Copy any built folder from `dist/` (or extract a zip from `dist/release/`) into `~/.themes/`:

```bash
mkdir -p ~/.themes
cp -r dist/plain-dark ~/.themes/plain-dark
```

Then open **System Settings → Themes** and select **Plain-Dark** for **Desktop**, **Applications**, and **Window Borders**.

---

## Creating a Custom Variant

1. Create a new file in `src/variants/<your-theme>.scss`.
2. Configure `../colors` using `@use "../colors" with (...)`, then import `@use "../cinnamon";`:

```scss
// src/variants/my-theme.scss
@use "../colors" with (
  $bg-elevated: #2a2a2e,
  $bg: #1c1c1f,
  $bg-dark: #141416,
  $bg-crust: #0d0d0f,
  $fg: #f2f2f5,
  $on-accent: #ffffff,
  $accent: #10b981,
  $accent-strong: #059669,
  $panel-bg: rgba(20, 20, 22, 0.90),
  $border-radius: 8px,
);
@use "../cinnamon";
```

3. Optionally add an entry for `my-theme` under `"variants"` in `theme.json` to customize its `Name`, `Comment`, `ButtonLayout`, `IconTheme`, or `CursorTheme` in `index.theme`.

4. Build or live-test your variant:

```bash
ctb build my-theme
ctb dev my-theme
```

### Core Color & Geometry Tokens (`src/_colors.scss`)

| Token | Role |
| --- | --- |
| `$bg-elevated` | Elevated surfaces: submenus, app list scrollview, sound player |
| `$bg` | Primary surface: popup menus, notifications, GTK windows |
| `$bg-dark` | Panels, OSD, and GTK headerbar/titlebar background |
| `$bg-crust` | Deepest overlays: tooltips, run dialog, expo, modals |
| `$fg` | Primary text/icons — also drives text opacity scale and hover/active overlays |
| `$on-accent` | Text/icon color rendered on top of `$accent` (selection, today in calendar) |
| `$accent` | Focus rings, active sliders, selections, focused window indicator |
| `$accent-strong` | Saturated accent variant used in SVG assets (checkbox, toggle, corner ripple) |
| `$error`, `$warning`, `$success`, `$link` | Semantic status and link colors |
| `$wm-close`, `$wm-close-active` | Close button colors (also applied to `close*.svg`) |
| `$wm-maximize`, `$wm-minimize` | Window control hover/active colors (also applied to GTK 3/4) |
| `$border-radius`, `$border-radius-lg`, `$border-radius-pill` | Controls (`6px`), popups/modals (`12px`), pills (`9999px`) |

### Optional Component Overrides

Any derived token in Layer 2 of `src/_colors.scss` can also be overridden inside `with (...)`:

- **Surfaces**: `$panel-bg`, `$osd-bg`, `$menu-bg`, `$submenu-bg`, `$notification-bg`, `$tooltip-bg`, `$modal-bg`, `$expo-bg`
- **Borders & states**: `$border-color`, `$border-subtle`, `$border-outer`, `$hover-bg`, `$active-bg`, `$surface-fill`
- **Shadows**: `$shadow-color`, `$shadow-sm`, `$shadow-md`, `$shadow-lg`

> **Tip for light themes:** Override `$tooltip-bg`, `$modal-bg`, and `$border-outer` for clean contrast against light backgrounds (see `src/variants/plain-light.scss`).
