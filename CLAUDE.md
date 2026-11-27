# CLAUDE.md

Windows 7 Aero theme for Vesktop / Discord + Vencord. SCSS in `src/` compiles into two
standalone CSS themes. See README.md for the user-facing description.

## Build & deploy

```bash
pixi run build        # or: bun install && bun run build
```

`build.js` does three things:
1. Wraps `node_modules/7.css/dist/7.css` into `src/_win7-layer.scss` (`@layer win7`), and embeds `fonts/selawik/*.woff2` into `src/_fonts.scss`. Both files are **generated and gitignored**, so never edit them.
2. Compiles `src/theme.scss` into `theme.css` (about 220 KB, mostly inlined 7.css and the Selawik font as base64).
3. Compiles `src/glass.scss` into `win7-aero-glass.css` (optional add-on).

Vencord metadata headers (`@name`, `@version`) live in `build.js` as `VENCORD_HEADER` / `GLASS_HEADER`. Bump both versions together.

`theme.css` and `win7-aero-glass.css` are build outputs and are **gitignored**. Users get them from GitHub Releases or from the orphan `dist` branch (raw.githubusercontent.com links, which Vencord's Online Themes needs), both published by the workflow. Never commit them, never hand-edit them, and rebuild after editing `src/`.

**Local testing (Flatpak Vesktop):** the themes folder is
`~/.var/app/dev.vencord.Vesktop/config/vesktop/themes/`. Flatpak can't follow symlinks into
`~/Projekty` unless it's given an override (`flatpak override --user --filesystem=/var/home/rob/Projekty/win7-discord:ro dev.vencord.Vesktop`), so right now the folder holds **plain copies**. After each build, copy:

```bash
cp theme.css win7-aero-glass.css ~/.var/app/dev.vencord.Vesktop/config/vesktop/themes/
```

Vencord reloads themes when the file changes. Transparency changes need a full Vesktop restart.
There's no automated test. Verifying means checking it in Vesktop in Light, Dark, Darker and Midnight, each with and without the glass add-on.

## Architecture

Cascade order (lowest to highest): `@layer win7` (7.css), then `@layer win7-isolate`, then unlayered (Discord's CSS and this theme).

- `_win7-isolate.scss` reverts 7.css's **bare element** rules (`button`, `[role=button]`, `input`, `[role=tooltip]`, `a`, …) so they don't leak onto Discord's DOM. Its `--w7-*` variables and class components (`.window`, `.title-bar`) stay usable. If a 7.css element style leaks somewhere, add the selector **here**. Don't patch it with unlayered `min-width: 0` / `height: auto` overrides, because those also override Discord and break layout.
- `_base.scss` defines every colour as `--w7a-*` custom properties, with one block for light and one for dark (`.theme-dark/-darker/-midnight`). Component partials paint **only** with `--w7a-*` variables, so one set of rules covers both modes. New colours go into both palettes.
  - Palette selectors use `:not(#w7-never)` to get one ID of specificity, which beats Discord's `.theme-*` token declarations without `!important`.
  - The light selector is `:root:not(.theme-dark…)` so light tokens never leak into dark mode.
  - Nitro client themes are neutralised by setting `--background-gradient-*: initial` in the shared block.
- `glass.scss` is a separate theme file. It uses **two** IDs (`:not(#w7-never):not(#w7-glass)`) so it overrides `_base.scss` whatever order Vencord loads the files in. It overrides `--w7a-*` with translucent values through the `client()` / `pane()` helpers (`color-mix` with `--w7a-client-alpha` / `--w7a-pane-alpha`). User-tunable variables are `--w7a-glass-tint`, `--w7a-pane-alpha` and `--w7a-client-alpha`. These are documented in the README, so keep them stable.
- Partials: `_variables` (Sass tokens, `cls()`), `_surfaces` (title bar, sidebars, panels), `_controls` (`push-button` / `default-button` mixins, inputs, scrollbars), `_channels` (`explorer-hover` / `explorer-selected` mixins), `_messages`, `_modals` (dialogs, context menus), `_selection`, `_fixes` (settings, quick switcher, autocomplete).

## Selector rules

- Discord classes are hashed (`panels_c48ade`, `name__2ea32`) and the hashes change between builds. Use `#{cls(name)}` from `_variables.scss`, never `[class*="name"]`. `cls()` matches the exact name prefix, so `cls(menu)` doesn't match `menuItem_`.
- Use stable attributes where they exist: `li[id^="chat-messages-"]`, `a[data-list-item-id^="channels___"]`, `[role="menu"]`, `[role="dialog"]`, `aria-*`.
- Prefix with `#app-mount` when you need specificity, rather than `!important`.

## Design rules

- Stay faithful to Windows 7: no coloured buttons, and destructive actions use red **text**.
- Things that act as toggles (Friends page tabs, DM sidebar nav rows such as Friends, Nitro, Shop and Quests) use `toggle-button($selected)` in `_controls.scss`: a push button that stays pressed while selected. DM *conversation* rows stay Explorer list items. `$dm-nav-button` in `_variables.scss` tells the two apart.
- Channel categories are a classic Win7 TreeView (`_channels.scss`): a `+`/`−` box drawn on `[aria-expanded]::before` (Discord's chevron hidden) and dotted connectors on each channel `<li>` after a category. Discord's list is flat (categories and channels are sibling `<li>`s), so the connectors are per-row pseudo-elements. Geometry lives in the `$tree-*` Sass variables and colours in `--w7a-tree-*`.
- Push buttons are always drawn **unfocused**: no cyan default-button glow and no focus rectangle, even on primary actions.
- Button state animation: CSS can't interpolate gradients, so the face is built from `@property`-registered colours (`--w7b-c1..c4`, `--w7b-split`, registered in `_controls.scss`) that get animated. Per-state stops are `--w7a-btn-{n,h,p}{1..4}` in both palettes of `_base.scss`. Use the `aero-face(n|h|p)` mixin, `$aero-face-bg` and `fade($fade-in|$fade-out)` from `_variables.scss`. A transition takes the timing of the state being *entered*: hover fades in (`--w7a-btn-fade-in`, 0.2s), normal fades out slowly (`--w7a-btn-fade-out`, 1s), and pressed is instant (`transition: none`). The static `--w7a-btn-bg/-hover-bg/-active-bg` stay for non-animated elements, so keep them in sync with the stops.
- High contrast is mandatory, so never put light text on a light surface. Muted text should be at least `#555` on white.
- Fonts: the stack is Segoe UI, then Selawik, Open Sans, Noto Sans (`$font-primary`), with Consolas for code. Segoe UI is licensed, so never embed it. Selawik (Microsoft's OFL Segoe UI substitute) is embedded: `build.js` turns `fonts/selawik/*.woff2` into the generated, gitignored `src/_fonts.scss` (regular 100–500, semibold 600, bold 700–900). Because Discord hard-codes `gg sans`, `_base.scss` forces `var(--font-primary)` on every element except code.
- Keep the theme self-contained, with no external URLs. Assets go in as data URIs.

## Working notes

- Git repo on branch `main`, remote `origin` = github.com/RobusTetus/win7-discord. Keep commits atomic (one logical change each, source and rebuilt CSS can go together).
- `.github/workflows/release.yml` builds on every push to `main` and publishes release `v<@version from build.js>` with `theme.css` and `win7-aero-glass.css`. The same version replaces the release's files, and a bumped version creates a new release, then deletes every other release and its tag, so only the latest release exists. It also force-pushes the built files as a single commit to the `dist` branch.
- `skills/` is unrelated to the theme and holds a generic agent skill.
- Update README.md (Features, Project Structure, QuickCSS variables) when behaviour or files change.
