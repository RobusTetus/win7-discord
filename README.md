# Windows 7 Aero for Discord

A faithful Windows 7 Aero-inspired Vencord theme for [Vesktop](https://github.com/Vencord/Vesktop) and Discord with Vencord. It uses [7.css](https://github.com/khang-nd/7.css) inlined into a CSS cascade layer (`@layer win7`) as its visual foundation, paired with authentic Aero Glass title bars, Windows Explorer sidebars, high-contrast typography, and classic beveled buttons.

## Features

- **Light & Dark:** follows Discord's appearance setting. *Light* is a faithful Windows 7 Aero look; *Dark*, *Darker* and *Midnight* get a matching dark Aero glass variant. Nitro client themes are neutralised so they don't paint over the Aero surfaces.
- **Authentic Windows 7 push buttons:** the exact 7.css glossy gradient, always drawn in the unfocused state (no default-button glow or focus rectangle), with Windows 7's state animation: a quick fade to blue on hover, a slow fade back out, and an instant press. Windows-style disabled buttons. Like Windows 7, there are no coloured buttons: destructive actions use red text.
- **Segoe UI everywhere:** all text uses Segoe UI, the Windows 7 font. Where Segoe UI isn't installed (Linux, macOS), the theme falls back to an embedded copy of [Selawik](https://github.com/microsoft/Selawik), Microsoft's open-source Segoe UI substitute. Code blocks stay monospace.
- **100% Self-Contained:** `7.css` is inlined directly into `theme.css` with all icons and assets embedded as base64 data URIs. No external CDN requests needed.
- **High-Contrast Typography:** No light-on-light text! All labels, timestamps, member statuses, and channel names use high-contrast Windows 7 colors with crisp contrast on light surfaces.
- **Aero Glass Headers:** Realistic Aero top sheen, with the classic white title glow in Light mode.
- **Windows 7 caption buttons:** glossy minimize/maximize and the wide red close button when using Discord's title bar in Vesktop.
- **Windows Explorer Sidebars:** Channel navigation pane with classic hover/selection highlights. Categories are drawn as a classic Windows 7 TreeView, with `+`/`−` expander boxes and dotted connector lines to their channels. The settings navigation is an Explorer pane too, with sub-sections hanging off their page as a dotted TreeView.
- **Toggle buttons:** the Friends page tabs and the DM sidebar's Friends / Nitro / Shop / Quests rows are push buttons that stay pressed while selected. DM conversations stay Explorer list items.
- **Windows 7 infotips:** tooltips are square-cornered gradient boxes with a thin border and soft shadow; their pointer arrow is recoloured to match the edge it grows out of.
- **Classic Win7 Controls:** Authentic beveled buttons and text boxes, Windows 7 scroll bars (arrow buttons, gripper thumb, hover/pressed states) on every Discord scroller, Notepad-style code blocks, and desktop context menus.
- **Layer Isolation:** 7.css's bare element rules (`button`, `[role=button]`, `input`, `[role=tooltip]`, …) are reverted in a later cascade layer (`@layer win7-isolate`), so they never leak onto Discord's UI, while Discord's own sizing and layout rules stay untouched.

## Install

### Vesktop

**Online (auto-updating):** in **Vencord Settings → Themes → Online Themes**, add:

```
https://raw.githubusercontent.com/RobusTetus/win7-discord/dist/theme.css
```

Use the `raw.githubusercontent.com` link: Vencord blocks themes from `github.com` download links.

**Offline:**

1. Download `theme.css` from [Releases](https://github.com/RobusTetus/win7-discord/releases/latest).
2. Copy it into Vesktop's themes folder:
   - Linux: `~/.config/vesktop/themes/`
   - Linux (Flatpak): `~/.var/app/dev.vencord.Vesktop/config/vesktop/themes/`
   - Windows: `%APPDATA%\vesktop\themes\`
   - macOS: `~/Library/Application Support/vesktop/themes/`

   (You can open the folder with **Vencord Settings → Themes → Open Themes Folder**.)
3. In **Vencord Settings → Themes**, enable **Windows 7 Aero**.

Switch Discord's **Appearance** between Light and Dark to choose the classic Aero or the dark glass variant.

### Aero Glass (window transparency)

`win7-aero-glass.css` is an optional add-on that turns the window frame (title bar, server rail) into real translucent Aero glass, while channel list, chat and member list stay frosted but readable — the way Windows 7 did it.

1. Add it next to `theme.css` and enable **both**: either as an Online Theme,

   ```
   https://raw.githubusercontent.com/RobusTetus/win7-discord/dist/win7-aero-glass.css
   ```

   or download `win7-aero-glass.css` from [Releases](https://github.com/RobusTetus/win7-discord/releases/latest) into the themes folder.
2. **Linux / macOS:** Vencord Settings → enable **Enable window transparency**, then fully restart Vesktop.
   **Windows:** Vesktop Settings → **Transparency Options** → *Acrylic* (blur) or *Mica*, then fully restart.
3. Blur behind the window comes from your compositor:
   - **KDE Plasma:** install the *Better Blur* KWin effect (`kwin-effects-forceblur`) and add `vesktop` to its window-class list.
   - **GNOME:** *Blur my Shell* → Applications → add Vesktop.

Without blur the desktop shows through sharply, so you may want lower transparency. Tune it in QuickCSS:

```css
:root {
  --w7a-glass-tint: rgba(110, 165, 225, 0.3); /* frame colour, like Win7 "Color and Appearance" */
  --w7a-pane-alpha: 74%;                      /* channel list + member list opacity */
  --w7a-client-alpha: 86%;                    /* chat opacity */
}
```

Button animation speed can be tuned the same way (Windows 7-like defaults shown):

```css
:root {
  --w7a-btn-fade-in: 0.2s;  /* normal → hover, and release after a click */
  --w7a-btn-fade-out: 1s;   /* hover → normal */
}
```

Don't enable the add-on without window transparency: the frame would just show the window's solid fallback colour.

### Discord with Vencord

Same as above: add the `raw.githubusercontent.com` link(s) under **Online Themes**, or put the downloaded files into Vencord's themes folder.

## Building from Source

Requirements: [Bun](https://bun.sh) (or Node.js).

```bash
# Install dependencies
bun install

# Compile the standalone theme.css
bun run build
```

With [pixi](https://pixi.sh) you can just run `pixi run build` (it provides Bun and installs dependencies).

While developing, copy the output into the themes folder after each build; Vencord reloads a theme when its file changes (transparency changes need a full restart):

```bash
cp theme.css win7-aero-glass.css ~/.config/vesktop/themes/
```

A symlink also works for native Vesktop. Flatpak Vesktop can't follow a symlink into your project folder unless you grant it access (`flatpak override --user --filesystem=<project>:ro dev.vencord.Vesktop`).

This runs [build.js](build.js), which inlines 7.css and the Selawik font and compiles `src/theme.scss` into `theme.css` and `src/glass.scss` into `win7-aero-glass.css`.

The built CSS files are not committed to `main`. A GitHub Actions workflow builds them on every push to `main`, publishes them as the latest release (tagged with the `@version` from `build.js`), and force-pushes them to the `dist` branch that the raw links point at.

## Project Structure

```
├── build.js             # Build script (inlines 7.css + Selawik, runs Dart Sass)
├── package.json
├── pixi.toml            # `pixi run build` (provides Bun)
├── .github/workflows/release.yml # Build, publish release + dist branch
├── theme.css            # Build output (not in git, published via Releases)
├── win7-aero-glass.css  # Build output for the glass add-on (not in git)
├── fonts/selawik/       # Selawik WOFF2 files + OFL license (embedded by build.js)
└── src/
    ├── theme.scss       # Master stylesheet entry
    ├── glass.scss       # Entry for the glass add-on (win7-aero-glass.css)
    ├── _variables.scss  # Aero palette, gradients, fonts, cls() class matcher
    ├── _base.scss       # Light (Aero) + Dark (Aero glass) palettes as --w7a-* variables
    ├── _surfaces.scss   # Aero titlebars, sidebars, panels, chat client area
    ├── _controls.scss   # Windows 7 buttons, text boxes, and scrollbars
    ├── _channels.scss   # Explorer channel list hover & selection states
    ├── _messages.scss   # Chat stream, Notepad code blocks, embeds, reactions
    ├── _modals.scss     # Windows 7 dialog windows & desktop context menus
    ├── _selection.scss  # Aero blue text selection and tooltips
    ├── _fixes.scss      # Settings pages, quick switcher, autocomplete
    ├── _win7-isolate.scss # Cascade layer that stops 7.css element rules leaking onto Discord
    ├── _fonts.scss      # GENERATED by build.js (embedded Selawik @font-face)
    └── _win7-layer.scss # GENERATED by build.js (7.css wrapped in @layer win7)
```

## Writing selectors

Discord's class names are generated (`name__2ea32`, `panels_c48ade`) and change hash between builds. Use the `cls()` helper from `_variables.scss` instead of `[class*="…"]`:

```scss
#app-mount #{cls(panels)} { … }   // matches `panels_xxxx`, but not `panelsWrapper_xxxx`
```

Prefer stable attributes where Discord provides them (`li[id^="chat-messages-"]`, `a[data-list-item-id^="channels___"]`, `[role="menu"]`, `[role="dialog"]`).

## License notes

The embedded Selawik font is © 2015 Microsoft Corporation and licensed under the SIL Open Font License 1.1, see [fonts/selawik/OFL.txt](fonts/selawik/OFL.txt).
