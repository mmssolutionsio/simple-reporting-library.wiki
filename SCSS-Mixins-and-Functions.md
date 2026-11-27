**English** · [Deutsch](SCSS-Mixins-and-Functions-de)

# SCSS Mixins and Functions

Everything is available through one module:

```scss
@use 'srl';
```

Each module is forwarded with a prefix: `srl.system-*`, `srl.grid-*`, `srl.colors-*`, `srl.typography-*`, `srl.spacer-*`, `srl.helpers-*`, `srl.editor-*`, `srl.fonts-*`, `srl.button-*`. `meta` is forwarded without a prefix. The `%placeholders` from `src/assets/scss/placeholders/` are loaded through `srl` as well, but mixins, functions and variables in those files are **not** available as `srl.…` (see [[SCSS Placeholders]]).

Font Awesome is a separate module: `@use 'srl/fa';`.

---

## system

| API | Description |
|---|---|
| `srl.$system-build` | Current target: `app`, `editor`, `pdf`, `word`, `xbrl` |
| `srl.$system-environment` | `development` or `production` |
| `srl.system-size-unit($px, $unit: false)` | Converts a unitless px value to the build unit (`rem`, or `pt` in Word). Values with a unit are returned unchanged; `false`/`null` become `unset`. Optional target unit: `rem`, `pt`, `px`, `in`, `cm`, `mm`, `pc`, `Q`, `em`. |
| `srl.system-add-root-style($name, $value, $breakpoint: false, $behavior: false)` | Registers a CSS variable `--$name` on `:root`. With `$breakpoint`, the value applies only in that breakpoint. With `$behavior` `up` or `down`, it applies from or up to that breakpoint. |
| `srl.system-root-style($name, $default: unset)` | Reads a variable: `var(--$name, $default)`. In Word builds it returns the resolved value. |
| `srl.system-strip-unit($n)`, `srl.system-round-if-unit($n)`, `srl.system-map-get-next($map, $key)` | Small helpers |

```scss
// Responsive custom variable
@include srl.system-add-root-style(srl-header-height, srl.system-size-unit(64));
@include srl.system-add-root-style(srl-header-height, srl.system-size-unit(96), desktop, up);

.srl-header { height: srl.system-root-style(srl-header-height); }

// Target-specific styles
@if srl.$system-build == 'pdf' { … }
```

Prefer `system-add-root-style` over hard-coded media queries for values that change per breakpoint. It keeps Word output working, because Word gets the resolved value.

Word has no CSS custom properties. In code that also compiles for Word (e.g. `general.scss`), never write `var(--srl-…)` by hand; use `srl.system-root-style()` or the token functions.

`srl.system-size-unit()` converts only unitless numbers other than `0`. A value that already has a unit is returned as it is: write `12pt` directly instead of `srl.system-size-unit(12pt)`.

## grid

### Media queries

| Mixin | Media query |
|---|---|
| `srl.grid-media-up($bp)` | from `$bp` upwards (no query for the base breakpoint) |
| `srl.grid-media-down($bp)` | up to the end of `$bp` |
| `srl.grid-media($bp)` | only within `$bp`; `print` → `@media print` |
| `srl.grid-media-between($from, $to)` | from start of `$from` to end of `$to` |

```scss
.my-teaser {
  flex-direction: column;
  @include srl.grid-media-up(tablet-ls) { flex-direction: row; }
}
```

### Layout

| Mixin / function | Description |
|---|---|
| `srl.grid-container()` | `max-width` + inline padding from `grid.containers` |
| `srl.grid-container-fluid()` | Inline padding only |
| `srl.grid-row()` | CSS grid with the column count and gaps of the current breakpoint |
| `srl.grid-col($span, $bp: false, $bp-end: false)` | Spans `$span` columns. With `$bp`, **only within the range of `$bp`**; with `$bp` and `$bp-end`, from the start of `$bp` to the end of `$bp-end` |
| `srl.grid-offset($offset, $bp: false)` | Starts the element after `$offset` columns. With `$bp`, **only within the range of `$bp`** |
| `srl.grid-pdf-flex-col($span)` | Width of `$span` print columns (PDF uses flex instead of CSS grid) |
| `srl.grid-calculate-pdf-col-span-minus-one-gutter($span)`, `…-plus-one-gutter($span)`, `srl.grid-calculate-pdf-col-start($col)` | PDF width/position calculations |
| `srl.grid-get-container-max-width()`, `srl.grid-get-container-padding()`, `srl.grid-get-gutter-columns()`, `srl.grid-get-gutter-column-gap()`, `srl.grid-get-gutter-row-gap()` | Current grid values as `var(…)` |
| `srl.grid-get-breakpoint($bp)` | `var(--srl-breakpoint-<bp>)`; fails for an unknown breakpoint. Before 1.0.55 it returned a variable with a double hyphen that does not exist |

```scss
.my-layout {
  @include srl.grid-container();
  @include srl.grid-row();

  &__main {
    @include srl.grid-col(4);
    @include srl.grid-media-up(desktop) { @include srl.grid-col(8); }
  }
  &__aside {
    @include srl.grid-col(4);
    @include srl.grid-media-up(desktop) { @include srl.grid-col(4); }
  }
}
```

> **`grid-col($span, $bp)` is not "from `$bp` upwards".** It uses `grid-media($bp)`, which ends one pixel before the next breakpoint. `srl.grid-col(8, desktop)` therefore does not apply on `desktop-large`. For "from this breakpoint on", wrap the call in `srl.grid-media-up($bp)` as shown above. The same applies to `grid-offset`.

For the usual component widths, use the ready-made placeholders (`%srl-regular-width`, `%srl-wide-width` …) instead. They already handle PDF, Word and XBRL.

## colors

| API | Description |
|---|---|
| `srl.colors-<name>()` | Generated for each color, e.g. `srl.colors-primary-1000()` |
| `srl.colors-get($name)` | Same with the name as an argument (fails if the color does not exist) |

## typography

| API | Description |
|---|---|
| `@include srl.typography-<name>($margins: false)` | Generated for each text style. Sets all font properties; with `true` also `margin-top`/`-bottom` |
| `@include srl.typography-get($name, $margins: false)` | Same with the name as an argument |
| `srl.typography-get-font-size($name)`, `-get-line-height`, `-get-font-family`, `-get-font-weight`, `-get-font-style`, `-get-font-color`, `-get-letter-spacing`, `-get-text-transform`, `-get-margin-top`, `-get-margin-bottom` | Single values |
| `@include srl.typography-set-font-size($name, $value)` (and `set-…` for every property) | Overrides a property of the text style locally (sets the CSS variable) |

```scss
.srl-quote {
  @include srl.typography-quote();

  &--small { @include srl.typography-set-font-size(quote, 18); }
}
```

- Use the **mixin** for a complete text style and the **getters** when you only need single values, e.g. table cells that take the size from one style and the weight from another, or a list that sits on the line grid of the running text: `line-height: srl.typography-get-line-height('paragraph');`.
- The mixin and most getters fail with a Sass `@error` for an unknown name. `get-font-weight`, `get-letter-spacing` and `get-text-transform` do **not** check the name and silently return `var(--…, unset)`. Double-check names you pass to them.
- If a look exists as its own text style, change that entry in `srl.config.json` instead of overriding it in component SCSS (see [[Best Practices]]).

## spacer

| API | Description |
|---|---|
| `srl.spacer-get($n)` | Spacing value `$n` as `var(--srl-spacer-$n)` |
| `srl.spacer-margin($n)`, `-margin-block`, `-margin-inline`, `-margin-top`, `-margin-right`, `-margin-bottom`, `-margin-left` | Margin mixins |
| `srl.spacer-padding($n)`, `-padding-block`, `-padding-inline`, `-padding-top`, `-padding-right`, `-padding-bottom`, `-padding-left` | Padding mixins |
| `srl.spacer-gap($n)`, `-row-gap`, `-column-gap` | Gap mixins |
| `srl.spacer-component-margin($group-or-map)` | Spacing between neighbouring components, see [[Design Tokens#spacermarginsgroup--spacing-between-components]] |

Outside Word, the margin and padding mixins write logical properties (`margin-block-start` …). In Word they write physical ones.

## helpers

| Mixin | Description |
|---|---|
| `srl.helpers-trim-margins` | No top margin on the first child, no bottom margin on the last child |
| `srl.helpers-list-reset()` | Removes list styling |
| `srl.helpers-list-default($style: circle)` | Default list styling |
| `srl.helpers-clearfix` | Clears floats |
| `srl.helpers-editor-label($text)` | Label in the top-left corner of a component in the Livingdocs editor |
| `srl.helpers-editor-label-with-icon($text, $icon: grip-dots-vertical)` | Editor label with a Font Awesome icon |
| `srl.helpers-editor-label-icon($icon: grip-dots-vertical)` | Round icon label that appears on hover |

Use the editor labels in `scss/editor.scss` of a component, e.g. for containers that look empty in the editor:

```scss
.srl-pdf-pagebreak { @include srl.helpers-editor-label('PDF page break'); }
```

## editor

Shared styles for the Livingdocs editor (since 1.0.56). The `ldd` build includes them automatically, after the project's `general.scss` and before its `ldd.scss`, `editor.scss` and the component styles. They are not part of app, PDF, Word or XBRL. Importing `srl` alone emits no editor rules.

They cover component highlights, placeholders (`.srl-placeholder`, `.srl-placeholder__text`), inline markers for key figures (`span.srl-key-figure`), facts (`span.srl-fact`), nowrap and temporary highlights, heading labels and the helper components. They use the project tokens where they exist and fall back to built-in values otherwise, e.g. for spacer `1600` or the text styles `editor-label-text` and `editor-heading-label-text`.

| API | Description |
|---|---|
| `srl.editor-color($role)` | Editor color as `var(--srl-color-<token>, <fallback>)`. Roles: `highlight` (`shade-200`), `background` (`primary-1000`), `emphasis` (`primary-1000`), `text` (`white-1000`) |
| `srl.editor-spacer($token, $fallback)` | `var(--srl-spacer-<token>, $fallback)` |
| `@include srl.editor-inline-marker($accent, $background, $icon: null)` | Colored inline marker with padding and an optional Font Awesome icon |
| `@include srl.editor-placeholders`, `-key-figure`, `-fact`, `-nowrap`, `-highlight`, `-temp-highlight`, `-headings`, `-component-highlight`, `-components` | The single parts; `srl.editor-core-styles` includes all of them |

Placeholders take the full width and their own vertical padding (spacer `200`) and outer margin (spacer `1600`).

Keep project-specific editor styles in `src/assets/scss/editor.scss`. It loads after the shared styles and overrides them at the same specificity. When you update an older project, remove the rules from its `editor.scss` that the shared styles now provide (placeholders, key figure, fact and nowrap markers), keep intentional changes and the `@use 'web';`. Rebuild and deploy the design to apply later changes of the shared styles.

## meta

| Function | Description |
|---|---|
| `srl.$meta` | The complete `meta` map from `srl.config.json` |
| `srl.get($path)` | Value at a path, e.g. `srl.get((table, border, regular, width))`. Returns `false` if missing |
| `srl.is($path)` | `true` if the path exists |

```scss
@use 'sass:map';
$border: map.get(srl.$meta, table, border, regular);
```

## button

| Mixin | Description |
|---|---|
| `srl.button-switch($selector)` | Applies the hover/focus/active colors of a button to `$selector` when the *parent* is hovered, focused or active (e.g. a whole teaser card controls its button) |

## Font Awesome (`@use 'srl/fa'`)

Free or Pro is selected automatically by the Vite aliases `fa-source` / `fa-font`.

| Mixin | Description |
|---|---|
| `fa.base()` | Base icon styles (font family, smoothing, line height …) |
| `fa.icon($name)` | Icon as `::before` in the default style |
| `fa.solid($name)`, `fa.regular($name)`, `fa.light($name)`, `fa.thin($name)`, `fa.brands($name)` | Icon as `::before` in a specific style (light/thin need Pro) |
| `fa.content($name, $style: solid)` | Sets only `content` (for your own `::before`/`::after`) |
| `fa.size($size)` | Icon size |

```scss
@use 'srl/fa';

.srl-download-link {
  @include fa.base();
  @include fa.solid(download);
}
```
