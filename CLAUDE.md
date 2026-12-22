# CLAUDE.md

Windows 7 Aero theme for Vesktop / Discord + Vencord. SCSS in `src/` compiles into two
standalone CSS themes. See README.md for the user-facing description.

## Build & deploy

```bash
pixi run build        # or: bun install && bun run build
```

`build.js` does three things:
1. Embeds `fonts/selawik/*.woff2` into `src/_fonts.scss`. That file is **generated and gitignored**, so never edit it.
2. Compiles `src/theme.scss` into `theme.css` (about 110 KB, over half of it the Selawik font as base64).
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

Variables first: `_tokens.scss` sets Discord's own colour variables, which recolours most of the app. The other partials only add what a variable can't express (gradients, tree lines, push-button faces). Before styling a component, check whether Discord paints it from a variable.

- `_tokens.scss` holds the light and dark palettes as `--w7a-*`, plus Discord's variables. Component partials paint **only** with `--w7a-*`, so one set of rules covers both modes. New colours go into both palettes.
  - Palette selectors use `:not(#w7-never)` to get one ID of specificity, which beats Discord's `.theme-*` declarations without `!important`.
  - The light selector is `:root:not(.theme-dark…)` so light colours never leak into dark mode.
  - Nitro client themes are neutralised by setting `--background-gradient-*: initial` in the shared block.
  - Fonts are set through `--font-*` and `--primitive-typography-family-*`. Don't bring back a `body *` font rule.
  - `--w7a-window-solid` / `--w7a-glass-solid` stay opaque under the glass add-on (dialogs).
- `glass.scss` is a separate theme file. It uses **two** IDs (`:not(#w7-never):not(#w7-glass)`) so it overrides `_tokens.scss` whatever order Vencord loads the files in. It overrides `--w7a-*` with translucent values through the `client()` / `pane()` helpers. User-tunable variables are `--w7a-glass-tint`, `--w7a-pane-alpha`, `--w7a-client-alpha`, `--w7a-btn-fade-in` and `--w7a-btn-fade-out`. These are documented in the README, so keep them stable.
- Partials: `_variables` (fonts, `cls()`, scroll bar glyphs), `_chrome` (title bar, rail, panes, user panel), `_lists` (Explorer rows, TreeView), `_controls` (buttons, text boxes, scroll bars), `_content` (messages, menus, dialogs, tooltips, settings).
- Keep Discord's layout. The user panel floats where Discord puts it; the lists are only shortened to end above it.

## Performance rules

- **Never use `:has()`.** Measured in Chromium on a mock page: any single `:has()` rule added about 65 ms to every DOM change, including each typed character.
- Start selectors for buttons with the `button` tag, so other elements skip the rule.
- Don't match pseudo-elements on every element (`#app-mount ::selection` cost 15 ms per restyle; `:root::selection` inherits).
- Animate only `opacity`.

## Selector rules

- Discord classes are hashed (`panels_c48ade`, `panels_pog62O`) and the hashes change between builds. Use `#{cls(name)}` from `_variables.scss`, never `[class*="name"]`. `cls()` matches the exact name prefix, so `cls(menu)` doesn't match `menuItem_`.
- Use stable attributes where they exist: `li[id^="chat-messages-"]`, `a[data-list-item-id^="channels___"]`, `[role="menu"]`, `[role="dialog"]`, `aria-*`.
- Prefix with `#app-mount` when you need specificity, rather than `!important`.

## Design rules

- Stay faithful to Windows 7: no coloured buttons, and destructive actions use red **text**.
- Things that act as toggles (Friends page tabs, DM sidebar nav rows such as Friends, Nitro and Shop) are push buttons that stay pressed while selected (`$tab` / `$nav` in `_controls.scss`). DM *conversation* rows stay Explorer list items.
- Channel categories are a Win7 TreeView (`_lists.scss`): a `+`/`−` box on the category and one dotted elbow per channel, drawn from its middle **up** to the row above, so the last channel ends in `└` without any rule knowing it is last. The list is flat and virtualised, so rows must not depend on their neighbours. Known limit: if the last channel of a category is a voice channel with people in it, the line runs down past them.
- Push buttons are always drawn **unfocused**: no cyan default-button glow and no focus rectangle, even on primary actions.
- Button fades: the hover face is a `::before` layer whose `opacity` fades in (`--w7a-btn-fade-in`, 0.2s) and slowly out (`--w7a-btn-fade-out`, 1s). Pressed is instant. Face colours are the per-state stops `--w7a-btn-{n,h,p}N` in both palettes.
- High contrast is mandatory, so never put light text on a light surface. Muted text should be at least `#555` on white.
- Fonts: the stack is Segoe UI, then Selawik, Open Sans, Noto Sans (`$font-primary`), with Consolas for code. Segoe UI is licensed, so never embed it. Selawik (Microsoft's OFL Segoe UI substitute) is embedded: `build.js` turns `fonts/selawik/*.woff2` into the generated, gitignored `src/_fonts.scss` (regular 100–500, semibold 600, bold 700–900).
- Keep the theme self-contained, with no external URLs. Assets go in as data URIs.

## Working notes

- Git repo on branch `main`, remote `origin` = github.com/RobusTetus/win7-discord. Keep commits atomic (one logical change each, source and rebuilt CSS can go together).
- `.github/workflows/release.yml` builds on every push to `main` and publishes release `v<@version from build.js>` with `theme.css` and `win7-aero-glass.css`. The same version replaces the release's files, and a bumped version creates a new release, then deletes every other release and its tag, so only the latest release exists. It also force-pushes the built files as a single commit to the `dist` branch.
- `skills/` is unrelated to the theme and holds a generic agent skill.
- Update README.md (Features, Project Structure, QuickCSS variables) when behaviour or files change.
