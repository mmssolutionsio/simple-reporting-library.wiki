**English** · [Deutsch](Web-App-Rendering-de)

# Web App Rendering

The web app does **not** render Livingdocs JSON. nswow delivers the already rendered article HTML, and the app compiles it at runtime as a Vue template.

## Content files

| Folder | Content |
|---|---|
| `public/html/<locale>/<article name>.html` | Rendered article HTML |
| `public/json/*.json` | Settings, routing, menus and translations |
| `public/images/`, `public/downloads/` | Media of the export |

These folders are gitignored. Without them the dev app has no articles.

The export is the **web** version: `data-remove-from-web` is already applied, the attributes for the other outputs are still there. PDF-only articles (covers, ToC, chapter covers, imprint) and PDF-only components are not in it.

The app does not apply `data-remove-from-web` itself, it relies on nswow. The proper place for it is the SRL's HTML preparation. To test locally with HTML that still contains it, hide `[data-remove-from-web='complete']` and set `[data-remove-from-web='transient']` to `display: contents` in `app.scss` (not in `web.scss`, which the editor shares), without committing it.

nswow adds two attributes that the SRL neither sets nor reads:

| Attribute | Where | Meaning |
|---|---|---|
| `data-li-document-ref="<id>"` | `span.srl-key-figure`, PDF ToC items | Livingdocs document id of the embedded key figure, or of the target article in the ToC |
| `data-linked-category="<category page name>"` | `th`/`td` of the notes column (`notes`) in financial tables | Category the cells link to (e.g. `notes_group`). The links in the cells are `a.note-link` with `data-note-target="popup"` |

## From HTML to Vue

The app fetches the article HTML and compiles it with `vue3-runtime-template` (preparation in `.srl/utils/html.ts`). Consequences for component templates:

- **Custom elements become Vue components:** `<srl-ld-…>` resolves to the Vue file of the component (see [[Components#vue-components]]), SRL elements like `<srl-category-accordion>` to the SRL runtime components.
- **Simple Vue syntax works in the exported HTML:** `v-slot="{ accordion }"`, `:prop="value"`. An element `<template-<name>>` becomes a named slot `<template #<name>>`.
- **Vue's whitespace handling applies:** whitespace-only text between tags that contains a line break is dropped, other whitespace runs become one space. (The Livingdocs design build already removes whitespace between tags; see [[Components#templates]].)
- Inline `<style>` blocks in the HTML are moved into one global style element.
- In table cells, line breaks inside `<span>` become `<br />`.

## Links

- Internal links become router links. `./<locale>/home` maps to the start page.
- Article links have the form `href="./<locale>/<slug>" data-article-name="<uuid>"`, some also `data-li-document-ref="<Livingdocs id>"`. In the PDF the same link points to `#srl-article-id-<Livingdocs id>`.
- Links with `data-note-target="popup"` and `data-article-name="<uuid>"` open the target article in a dialog instead of navigating.

## Customising runtime components

Put a Vue component with the same generated name into `src/components/` to replace an SRL runtime component, e.g. `src/components/Srl/Page/Dialog.vue` replaces `SrlPageDialog`. See [[Components#overriding-srl-runtime-components]].

## Other outputs

The same HTML export is the input for PDF, Word and XBRL. Use the `data-remove-from-<target>` attributes to filter elements per output, and `data-replace-tag` on every `<srl-ld-…>` element that stays in the XHTML (see [[Component Library#output-specific-markup]]).
