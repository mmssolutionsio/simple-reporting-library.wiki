# Design Tokens

`srl.config.json` in the project root holds the design tokens. `srl beaver` (also run automatically by the Vite plugin) turns them into SCSS modules under `srl/`.

| Section | Contents |
|---|---|
| `meta` | Component-level settings (title, list, quote, table, footnote, font weights, PDF margins, …) |
| `typography` | Text styles with font, size, line-height, weight and `media` overrides (`print`, `up.<breakpoint>`) |
| `colors` | Color palette |
| `spacer` | `margins` and `spacer` scales |
| `grid` | `containers`, `breakpoints`, `columns`, `gutter` |

## Using the tokens in SCSS

```scss
@use 'srl';
```

`srl/index.scss` forwards the modules with prefixes: `system-*`, `fonts-*`, `grid-*`, `colors-*`, `typography-*`, `helpers-*`, `spacer-*`, `button-*` and `meta`.

## Typography example

```json
{
  "name": "title-h1",
  "font-family": "Inter",
  "font-size": 30,
  "line-height": 1.14,
  "font-weight": 600,
  "media": {
    "print": { "font-size": "28pt" },
    "up": { "desktop": { "font-size": 56 } }
  }
}
```
