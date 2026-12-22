# Windows 7 Aero for Discord

A faithful Windows 7 Aero-inspired Vencord theme for [Vesktop](https://github.com/Vencord/Vesktop) and Discord with Vencord. Its look follows [7.css](https://github.com/khang-nd/7.css) and real Windows 7: authentic Aero Glass title bars, Windows Explorer sidebars, high-contrast typography, and classic beveled buttons.

## Features

- **Light & Dark:** follows Discord's appearance setting. *Light* is a faithful Windows 7 Aero look; *Dark*, *Darker* and *Midnight* get a matching dark Aero glass variant. Nitro client themes are neutralised so they don't paint over the Aero surfaces.
- **Authentic Windows 7 push buttons:** the exact 7.css glossy gradient, always drawn in the unfocused state (no default-button glow or focus rectangle), with Windows 7's state animation: a quick fade to blue on hover, a slow fade back out, and an instant press. Windows-style disabled buttons. Like Windows 7, there are no coloured buttons: destructive actions use red text.
- **Segoe UI everywhere:** all text uses Segoe UI, the Windows 7 font. Where Segoe UI isn't installed (Linux, macOS), the theme falls back to an embedded copy of [Selawik](https://github.com/microsoft/Selawik), Microsoft's open-source Segoe UI substitute. Code blocks stay monospace.
- **Lightweight:** most of the look comes from setting Discord's own colour variables. The theme uses no `:has()` selectors, which would make Discord restyle the whole window on every typed character.
- **100% Self-Contained:** all icons, glyphs and the fallback font are embedded in `theme.css` as data URIs. No external CDN requests needed.
- **High-Contrast Typography:** No light-on-light text! All labels, timestamps, member statuses, and channel names use high-contrast Windows 7 colors with crisp contrast on light surfaces.
- **Aero Glass Headers:** Realistic Aero top sheen, with the classic white title glow in Light mode.
- **Windows 7 caption buttons:** glossy minimize/maximize and the wide red close button when using Discord's title bar in Vesktop.
- **Windows Explorer Sidebars:** Channel navigation pane with classic hover/selection highlights. Categories are drawn as a classic Windows 7 TreeView, with `+`/`−` expander boxes and dotted connector lines to their channels. The settings navigation is an Explorer pane too, with sub-sections hanging off their page as a dotted TreeView.
- **Toggle buttons:** the Friends page tabs and the DM sidebar's Friends / Nitro / Shop / Quests rows are push buttons that stay pressed while selected. DM conversations stay Explorer list items.
- **Windows 7 infotips:** tooltips are square-cornered gradient boxes with a thin border and soft shadow; their pointer arrow is recoloured to match the edge it grows out of.
- **Classic Win7 Controls:** Authentic beveled buttons and text boxes, Windows 7 scroll bars (arrow buttons, gripper thumb, hover/pressed states) on every Discord scroller, Notepad-style code blocks, and desktop context menus.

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
  --w7a-btn-fade-in: 0.2s;  /* normal → hover */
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

This runs [build.js](build.js), which embeds the Selawik font and compiles `src/theme.scss` into `theme.css` and `src/glass.scss` into `win7-aero-glass.css`.

The built CSS files are not committed to `main`. A GitHub Actions workflow builds them on every push to `main`, publishes them as the latest release (tagged with the `@version` from `build.js`), and force-pushes them to the `dist` branch that the raw links point at.

## Project Structure

```
├── build.js             # Build script (embeds Selawik, runs Dart Sass)
├── package.json
├── pixi.toml            # `pixi run build` (provides Bun)
├── .github/workflows/release.yml # Build, publish release + dist branch
├── theme.css            # Build output (not in git, published via Releases)
├── win7-aero-glass.css  # Build output for the glass add-on (not in git)
├── fonts/selawik/       # Selawik WOFF2 files + OFL license (embedded by build.js)
└── src/
    ├── theme.scss       # Master stylesheet entry
    ├── glass.scss       # Entry for the glass add-on (win7-aero-glass.css)
    ├── _variables.scss  # Fonts, cls() class matcher, scroll bar glyphs (no CSS output)
    ├── _tokens.scss     # Light + dark palettes and Discord's own colour variables
    ├── _chrome.scss     # Title bar, caption buttons, server rail, panes, user panel
    ├── _lists.scss      # Explorer rows (channels, DMs, members, settings) and TreeView
    ├── _controls.scss   # Push buttons, text boxes, scroll bars
    ├── _content.scss    # Messages, menus, dialogs, tooltips, settings pages
    └── _fonts.scss      # GENERATED by build.js (embedded Selawik @font-face)
```

## Writing selectors

Discord's class names are generated (`panels_c48ade`, `panels_pog62O`) and change hash between builds. Use the `cls()` helper from `_variables.scss` instead of `[class*="…"]`:

```scss
#app-mount #{cls(panels)} { … }   // matches `panels_xxxx`, but not `panelsWrapper_xxxx`
```

Never use `:has()`: a single rule makes Chromium restyle the whole window on every change to the page. Set a Discord variable in `_tokens.scss` where one exists instead of styling a component.

Prefer stable attributes where Discord provides them (`li[id^="chat-messages-"]`, `a[data-list-item-id^="channels___"]`, `[role="menu"]`, `[role="dialog"]`).

## License notes

The embedded Selawik font is © 2015 Microsoft Corporation and licensed under the SIL Open Font License 1.1, see [fonts/selawik/OFL.txt](fonts/selawik/OFL.txt).
