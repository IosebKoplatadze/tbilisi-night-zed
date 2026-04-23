# Tbilisi Night for Zed — Project Guide

Zed extension that ships three theme variants. Pure declarative — no build step, no compiled code.

Port of the VS Code / Cursor theme at `~/repos/tbilisi-night`. Color choices derive from that repo; this one only restructures them into Zed's schema.

## Repo Layout

```
.
├── extension.toml             # Zed extension manifest
├── themes/
│   └── tbilisi-night.json     # all 3 variants (themes[] array)
├── README.md
├── LICENSE                    # MIT
├── CLAUDE.md                  # this file
└── .gitignore
```

One JSON file holds all three variants because Zed's theme schema permits a `themes: [...]` array.

## Theme Contract

Schema: `https://zed.dev/schema/themes/v0.2.0.json`

Top-level shape:

```json
{
  "$schema": "...",
  "name": "Tbilisi Night",
  "author": "Ioseb Koplatadze",
  "themes": [{ "name": "...", "appearance": "dark"|"light", "style": { ... } }, ...]
}
```

`style` covers:

- **UI surfaces**: `background`, `surface.background`, `elevated_surface.background`, `element.*`, `ghost_element.*`, `border*`
- **Text/icons**: `text*`, `icon*`
- **Chrome**: `status_bar.background`, `title_bar.background`, `toolbar.background`, `tab_bar.background`, `tab.{active,inactive}_background`
- **Editor**: `editor.foreground`, `editor.background`, `editor.gutter.background`, `editor.{active,highlighted}_line.background`, `editor.{line_number,active_line_number,invisible,wrap_guide,active_wrap_guide}`, `editor.document_highlight.{read,write}_background`
- **Terminal**: `terminal.{background,foreground,bright_foreground,dim_foreground}`, full `terminal.ansi.*` (16 colors)
- **Diagnostics**: `error`, `warning`, `info`, `hint`, `success`, `conflict`, `created`, `deleted`, `modified`, `renamed`, `hidden`, `ignored`, `predictive`, `unreachable` — each with `.background` and `.border`
- **Players**: array of `{cursor, background, selection}` — minimum 1 (cursor color), Zed cycles through for multi-cursor / collab
- **Syntax**: TextMate-style scope keys: `attribute`, `boolean`, `comment`, `comment.doc`, `constant`, `constructor`, `embedded`, `emphasis`, `emphasis.strong`, `enum`, `function`, `hint`, `keyword`, `label`, `link_text`, `link_uri`, `number`, `operator`, `predictive`, `preproc`, `primary`, `property`, `punctuation*`, `string*`, `tag`, `text.literal`, `title`, `type`, `variable`, `variable.special`, `variant`. Each entry: `{color, font_style, font_weight}`.

## Variant Mapping (sourced from VS Code repo)

| Variant | BG | FG | Accent | Source colors |
|---|---|---|---|---|
| Tbilisi Night | `#1a1625` | `#e8e3f0` | `#ff8c42` | tbilisi-night-color-theme.json |
| Tbilisi Night Light | `#faf8fc` | `#2d1f3d` | `#ff8c42` | tbilisi-night-light-color-theme.json |
| Tbilisi Night Storm | `#2d2a2e` | `#fcfcfa` | `#ffd866` | Monokai Pro derived |

## Workflows

### Local install for testing

```
cmd-shift-p → "zed: install dev extension" → pick this folder
```

After editing `themes/tbilisi-night.json`:

```
cmd-shift-p → "zed: reload extensions"
```

Theme changes apply immediately on reload — no restart needed.

### Drop-in user theme (no extension)

```bash
cp themes/tbilisi-night.json ~/.config/zed/themes/
```

Useful for iterating without touching the extension manifest. Restart Zed to pick up.

### Validate JSON

```bash
node -e "JSON.parse(require('fs').readFileSync('themes/tbilisi-night.json','utf8'))"
```

### Publish to Zed Extensions

Zed extensions are published via PR to the [zed-industries/extensions](https://github.com/zed-industries/extensions) repo:

1. Push this repo to GitHub.
2. Fork `zed-industries/extensions`.
3. Add as a submodule under `extensions/tbilisi-night`.
4. Add an entry to `extensions.toml` referencing this repo and version.
5. Open PR.

See [Zed extension docs](https://zed.dev/docs/extensions/themes) for canonical instructions.

## Gotchas

- **Color values must be valid hex** (`#rrggbb` or `#rrggbbaa`). Zed silently falls back if a key parses but is unknown — but won't load a theme with an invalid color. Validate after edits.
- **`font_weight`** is a number (`400`, `700`), not a string.
- **`font_style`** is `"italic"`, `"normal"`, or `null`.
- **`players` minimum 1**, recommended 8 (Zed cycles for multi-cursor + collab participants).
- **No `tokenColors` array** — Zed uses the `syntax` map instead. Scope names differ from VS Code TextMate scopes; map by intent (e.g. VS Code `entity.name.function` → Zed `function`).
- **`appearance`** ("dark" / "light") drives Zed's automatic light/dark switching when `theme: { mode: "system" }` is set in user settings.
