**English** · [Deutsch](Components-de)

# Components

This page explains how a component is built. For the components that ship with the package, see [[Component Library]].

Livingdocs components live in `livingdocs/` of the project:

```
livingdocs/
└── <NNN.Group>/
    └── <NNN.component-name>/
        ├── ld-conf.json        # name, label, properties, directives, allowedParents …
        ├── <name>.html         # Livingdocs component markup (exactly one .html)
        ├── <name>.vue          # optional – Vue component, global as <srl-ld-name>
        ├── <name>/             # optional – sub components used by the .vue file
        ├── properties.json     # optional – component properties (.json/.js/.ts)
        └── scss/
            ├── general.scss    # app, ldd, pdf, word – not xbrl
            ├── web.scss        # app + editor, only via @use "web"
            ├── app.scss
            ├── editor.scss     # Livingdocs editor (ldd), alias ldd.scss
            ├── pdf.scss
            ├── word.scss
            └── xbrl.scss       # must @use 'general' itself
```

## Naming and order

- Numeric prefixes (`010.`, `020.` …) only define the order in the editor and in the aggregated SCSS. They are stripped from names. Keep them zero-padded, because the folders are sorted alphabetically. Renumbering is safe: only the order changes.
- **The folder name without prefix must equal `name` in `ld-conf.json`.** Otherwise the component is not listed in its group and the design validator fails. Keep the folder name, the `ld-conf.json` name, the file name `<name>.html` and the BEM block class `srl-<name>` identical.
- A folder only counts as a component if it contains an `.html` file and an `ld-conf.json`.
- Every group folder becomes a group, even without components. The group label is the folder name without prefix; the first `_and_` becomes ` / `, every other `_` becomes a space (`140.Key_Figures` → "Key Figures", `150.Very_Long_Name` → "Very Long Name"). Before version 1.0.55 only the first `_` was replaced. Labels must be unique.
- `999.Properties/` holds shared properties that components reference by name in `ld-conf.json`. It is always imported after all components.
- **Only folders directly in `livingdocs/`.** The group mapper deletes plain files at that level.

## Templates

- BEM with the `srl-` prefix: block `srl-<name>`, elements `srl-<name>__<part>`. Grid components use `srl-grid` on the root and `srl-grid__inner` inside.
- Livingdocs directives (`doc-editable`, `doc-container`, `doc-image`, `doc-link`, `doc-include` …): names must be unique per component, `doc-link` may appear only once, and every directive configured in `ld-conf.json` must exist in the HTML.
- **Whitespace between tags is removed** when the design is built. Do not rely on spaces between inline elements; put them inside the text or use `&nbsp;`.
- Classes the editor should toggle belong in [[Component Properties]], not in the template.

## SCSS per target

The build collects the component SCSS per target into `.srl/imports/<target>.scss`:

| Component file | app | ldd (editor) | pdf | word | xbrl |
|---|---|---|---|---|---|
| `general.scss` | ✓ | ✓ | ✓ | ✓ | – |
| `app.scss` | ✓ | | | | |
| `editor.scss` / `ldd.scss` | | ✓ | | | |
| `pdf.scss` | | | ✓ | | |
| `word.scss` | | | | ✓ | |
| `xbrl.scss` | | | | | ✓ |
| `web.scss` | via `@use "web"` | via `@use "web"` | | | |

- Styles for web and editor go into `web.scss`; `app.scss` and `editor.scss` include it with `@use "web";`.
- Styles that should also appear in XBRL need `@use 'general';` in `xbrl.scss`. XBRL loses all `@media` blocks in the build (see [[Build#xbrl]]).
- Editor-only helpers (labels, borders, `srl.helpers-editor-label(…)`) go into `editor.scss`. Placeholders, inline markers (key figures, facts, nowrap) and heading labels come from the shared editor styles of the package; do not copy them into the project.
- If one `general.scss` needs target-specific rules, branch with `@if srl.$system-build == 'pdf' { … }`.

Order inside a target file: srl config and root variables → fonts → `src/assets/scss/general.scss` (not xbrl) → the shared editor styles (only `ldd`, see [[SCSS Mixins and Functions#editor]]) → the global target file → per component (alphabetical) `general.scss`, then the target file → properties → core styles.

## Vue components

Interactive behaviour of a component is implemented as a **Vue component in the component folder**. Example `040.Media/010.table/`:

```
010.table/
├── ld-conf.json
├── table.html
├── table.vue          # → global component SrlLdTable / <srl-ld-table>
└── table/
    ├── responsive.vue # sub components, imported by table.vue
    └── download.vue
```

- Every `.vue` file directly in the component folder is registered as a **global** async component named `SrlLd<Name>`. You can use it anywhere without an import, in the component HTML as `<srl-ld-<name>>`. The registration is generated automatically (`.srl/plugins/asyncLdComponent.ts`).
- `.vue` files in sub folders are not registered. Import them in the main component.

In the component HTML, wrap the editable Livingdocs markup with the custom element. The Vue component renders it through its `<slot />`:

```html
<div class="srl-table srl-margin-group-table">
  <srl-ld-table
    data-replace-tag="div"
    data-remove-from-xhtml="transient"
    data-remove-from-pdf="transient"
  >
    <div class="srl-table__container" doc-include="nswow-table">…</div>
  </srl-ld-table>
</div>
```

```vue
<script setup lang="ts">
const props = withDefaults(defineProps<{ responsive?: boolean; download?: boolean }>(), {
  responsive: true,
  download: false,
});
</script>

<template>
  <div>
    <TableResponsive v-if="props.responsive" />
    <slot />
    <TableDownload v-if="props.download" />
  </div>
</template>
```

> **Important: always set `data-replace-tag` on the custom element.**
> Every Vue custom element (`<srl-ld-…>`) **must** have a `data-replace-tag` attribute (e.g. `data-replace-tag="div"`), **unless** the element is removed from the XHTML output with `data-remove-from-xhtml`. Otherwise the unknown custom element stays in the XHTML/XBRL output and makes it inconsistent.
>
> | Custom element has … | OK? |
> |---|---|
> | `data-replace-tag="div"` | ✅ |
> | `data-remove-from-xhtml="complete"` or `"transient"` | ✅ |
> | a parent element has `data-remove-from-xhtml="complete"` (e.g. the video component root) | ✅ |
> | neither | ❌ breaks the XHTML |

See [[Component Library#output-specific-markup]] for all export attributes. How the app turns the exported HTML into Vue is described in [[Web App Rendering]].

### Overriding SRL runtime components

A Vue component in the project's `src/components/` replaces the SRL component with the same generated name, e.g. `src/components/Srl/Page/Dialog.vue` replaces `SrlPageDialog`. This is the intended way to customise SRL runtime components.

> `app.ts` with `data-autoload` / `src/Autoload.ts` is an outdated technique. Do not use it for new components.

## Example `ld-conf.json`

```json
{
  "name": "paragraph",
  "label": "Paragraph",
  "properties": ["pdf-spacer"]
}
```

## Example property (`999.Properties/alignment/properties.json`)

```json
{
  "horizontal-alignment": {
    "label": "Horizontal alignment",
    "type": "select",
    "options": [
      { "caption": "left" },
      { "caption": "center", "value": "srl-horizontal-center" },
      { "caption": "right", "value": "srl-horizontal-right" }
    ]
  }
}
```

## Managing components

```bash
npx srl create component        # new, empty component
npx srl add components          # pick from the library
npx srl add groups              # add whole groups
npx srl remove components       # then: npx srl map
```

See [[CLI]] for the details and pitfalls of each command.

## Design validator

The validator runs after the `ldd` build. It fails on:

- duplicate component names or group labels,
- properties used in `ld-conf.json` but not declared in any `properties.json`,
- `allowedParents` that do not exist (`root` is allowed),
- components without a group,
- duplicate or undeclared directives,
- `allowedChildren` or `defaultContent` that reference missing components.

It warns for declared but unused properties (`component properties […] are unused`). Treat that as a cleanup hint.

`srl build` still exits with code 0 when the validator fails, and everything after the `ldd` step is skipped. Check the log (see [[Build#check-the-result]]).

## Library

All components that ship with the package are listed in [[Component Library]]. Their options are listed in [[Component Properties]].
