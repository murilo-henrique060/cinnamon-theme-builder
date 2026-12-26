# Cinnamon Theme Builder

A modular SCSS theme builder for the **Cinnamon** desktop environment. Define a small set of color and geometry tokens in a variant file, run one `npm` command, and generate a complete, ready-to-install Cinnamon + GTK + Metacity theme.

## Features

- **Modular SCSS architecture**: Cinnamon styles are split into focused partials (`_common`, `_menu`, `_panel`, `_calendar`, `_notifications`, `_dialogs`, `_overview`, `_sound`).
- **Two-tier token system** (`src/_colors.scss`):
  - **Layer 1 (Core palette)**: ~14 core tokens (`$bg*`, `$fg`, `$on-accent`, `$accent`, semantic status colors, border radii) that define a theme's identity.
  - **Layer 2 (Semantic & component tokens)**: Derived automatically via Dart Sass (`color.change` / `color.mix`). Hover and active overlays derive from `$fg`, so **dark and light themes** adapt automatically without duplicating CSS rules. Every derived token uses `!default` for fine-grained overrides.
- **Complete metatheme output**: Builds `cinnamon/`, `gtk-2.0/`, `gtk-3.0/`, `gtk-4.0/`, `metacity-1/`, and `index.theme` in one pass.
- **Automatic asset recoloring & thumbnail generation**: Evaluates each variant's effective Sass tokens to recolor Cinnamon SVGs, Metacity SVGs, GTK 2 `gtkrc`, GTK 3/4 CSS, and dynamically render matching `thumbnail.png` previews (`cinnamon`, `gtk-3.0`, `gtk-4.0`, `metacity-1`).
- **Live preview workflow**: `npm run dev` symlinks the built theme into `~/.themes/`, applies it via `gsettings`, watches `src/` for changes, and cleans up on `Ctrl+C`.

---

## Quick Start

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Install dependencies
npm install

# 2. Build all variants into dist/
npm run build

# 3. Live-test a variant (symlink + watch + auto-reload; Ctrl+C to restore)
npm run dev -- plain-dark
```

---

## Commands

| Command | Description |
| --- | --- |
| `npm run build` | Build all variants in `src/variants/` into `dist/<variant>/` |
| `npm run build -- <variant>` | Build one or more specific variants (e.g. `npm run build -- plain-dark plain-light`) |
| `npm run dev -- <variant>` | Live-test a variant: build, symlink to `~/.themes/`, apply, watch `src/`, clean up on `Ctrl+C` |
| `npm test -- <variant>` | Alias for `npm run dev -- <variant>` |
| `npm run clean` | Remove the `dist/` directory |

Pass `--no-apply` to `npm run dev` / `npm test` to skip automatic `gsettings` theme switching.

---

## Project Structure

```text
cinnamon-theme-builder/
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
│       ├── default.scss            # 1:1 baseline (Catppuccin Pink Dark)
│       ├── plain-dark.scss         # Neutral dark starter theme
│       └── plain-light.scss        # Neutral light starter theme
├── scripts/
│   ├── build.mjs                   # Dart Sass compiler + GTK/Metacity/SVG recoloring
│   ├── thumbnails.mjs              # Dynamic SVG-to-PNG thumbnail generator per variant
│   └── dev.mjs                     # Live test runner (symlink, watch, reload, cleanup)
├── dist/                           # Generated themes (git-ignored)
└── package.json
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
| `default` | Dark | 1:1 baseline matching the Catppuccin Pink Dark reference theme |
| `plain-dark` | Dark | Clean neutral charcoal palette with crisp blue accent — ideal dark starter |
| `plain-light` | Light | Clean neutral white/gray palette with crisp blue accent — ideal light starter |

---

## Installing a Theme Permanently

Copy any built folder from `dist/` into `~/.themes/`:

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

3. Build or live-test your variant:

```bash
npm run build -- my-theme
npm run dev -- my-theme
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

---

## How Asset Recoloring Works

During `npm run build`, `scripts/build.mjs` evaluates each variant's effective Sass tokens and applies them across all theme layers:

- **Cinnamon SVGs** (`src/assets/*.svg`): `#f5c2e7` → `$accent`, `#ea76cb` → `$accent-strong`, `#f75a61`/`#ff7a80`/`#f38ba8` → `$wm-close`, `#d8354a`/`#ed547e` → `$wm-close-active`.
- **GTK 3 & GTK 4** (`gtk.css`, `gtk-dark.css`): Replaces base surface, accent, status, WM hex colors, and white/accent `rgba()` overlays using `$fg` and `$accent` RGB channels.
- **GTK 2** (`gtkrc`): Generates `gtk-color-scheme` entries from `$fg`, `$bg`, `$bg-dark`, `$accent`, `$on-accent`, and `$link`.
- **Metacity** (`metacity-1/assets/*.svg`): Recolors `#ffffff` window button icons to `$fg`.
