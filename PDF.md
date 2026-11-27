**English** · [Deutsch](PDF-de)

# PDF

The PDF is rendered by **PDFreactor** from the HTML export of nswow. The project supplies the CSS and a script.

## Pipeline

`src/entries/pdf.ts` is the entry of the `pdf` build. It imports all PDF styles and runs the PDF scripts:

```ts
import '#imports/pdf.scss'
import pdfPageRules from '#imports/pdf.scss?srl-page-rules'
import PDFNotes from 'srl/pdf/PDFNotes.ts'
import PDFNestedContainers from 'srl/pdf/PDFNestedContainers.ts'
import PDFSetPageNumbers from 'srl/pdf/PDFSetPageNumbers.ts'
import PDFPageReferenceColors from 'srl/pdf/PDFPageReferenceColors.ts'
import PDFImageFloats from 'srl/pdf/PDFImageFloats.ts'

document.addEventListener('DOMContentLoaded', () => {
  const noteClass = '.srl-category-notes_group, .srl-category-notes_holding'
  if (document.querySelector(noteClass)) {
    new PDFNotes({ noteClass })
  }
  new PDFNestedContainers({ selector: '.srl-nested-container' })
  new PDFSetPageNumbers({
    tocItemClass: '.srl-pdf-toc__item:not(.srl-pdf-toc__item--blank)',
    tocItemPageNumberClass: '.srl-pdf-toc__page-number',
  })
})

window.addEventListener('load', () => {
  PDFImageFloats(() => {
    new PDFNestedContainers({ selector: '.srl-nested-container' })
  })
  PDFPageReferenceColors(pdfPageRules)
})
```

This is the entry of the project skeleton since 1.0.58. Older projects keep their own `src/entries/pdf.ts`; add the new imports and the `load` block there to use the placement container, the reading flow and the page reference colors.

`?srl-page-rules` is handled by the SRL Vite plugin: after the SCSS is compiled, it returns only the `@page` blocks as a string. The complete stylesheet stays in `pdf.css`; nothing is duplicated in `pdf.js`.

The result is `.output/pdf/pdf.css` and `pdf.js`. The PDFreactor configuration references them (`userStyleSheets`, `userScripts` with `beforeDocumentScripts`). For customer-specific PDFs, see [[CLI#customer-builds--c]].

## Helpers in `srl/pdf/`

| Helper | Options | Effect |
|---|---|---|
| `PDFNestedContainers` | `selector` (default `.srl-nested-container`) | Adds `<class>-first` / `<class>-last` to each container, based on the component class of its first/last child (layout wrappers such as `srl-grid` are skipped). The `srl.spacer-component-margin` rules use these classes in the PDF build. |
| `PDFNotes` | `noteClass` (comma-separated selectors) | Same first/last marking for note groups; marks the last note per selector with `last-note`. |
| `PDFSetPageNumbers` | `tocItemClass`, `tocItemPageNumberClass` | Copies the `href` of each ToC item to `data-page-number` of its page number element. The CSS then shows the page with `content: target-counter(attr(data-page-number), page)`. |
| `PDFImageFloats` | optional callback, run after wrappers were lifted | Run in `load`. Lifts each active `pdf-placement-container` out of its column container into the page flow, copies the column count and gap and sets the trim offsets from the page margins. Then calls `PDFColumnReadingFlow`. Pass a callback that runs `PDFNestedContainers` again, because the lift changes the first/last children |
| `PDFColumnReadingFlow` | – | Called by `PDFImageFloats`. Builds the natural reading flow of column containers with `srl-pdf-columns-flow-around-image` |
| `PDFPageReferenceColors` | the compiled `@page` rules (`?srl-page-rules`) | Run in `load`, after `PDFImageFloats`. Applies the color scheme of a `pdf-page-reference` (`invert-cover`) to the margin boxes and running elements of its pages. Skips references with `pdf-hide-page-margin-boxes` |
| `Awesomizr.js` | – | PDFreactor's helper library |

## Document structure

nswow sends PDFreactor one HTML document with the whole report. Use these classes to target chapters and articles in the PDF styles and scripts:

- No doctype. `pdf.css` and `pdf.js` are inline in the head, the body has the class `pdf`.
- The first element is `p.srl-pdf-publication-title` with the publication name from the settings.
- One `div.srl-chapter.srl-<chapter name>` (`id="srl-chapter-id-<id>"`) per chapter. Chapter names are not translated: the class is the same in every language (e.g. `srl-business-report`).
- One `div.srl-article.srl-<article name>` (`id="srl-article-id-<id>"`, `lang`) per article. The class is the article name in lower case, with spaces as `_` and other punctuation removed (`05_06_14 Property, Plant and Equipment` → `srl-05_06_14_property_plant_and_equipment`).
- Articles of a category also get `srl-category-<category page name>`. `PDFNotes` selects the notes with it (`.srl-category-notes_group`).
- The ids are Livingdocs document ids. Links to other articles become `#srl-article-id-<id>` or `#<anchor>`. ToC items carry the target id again in `data-li-document-ref`.
- The order follows the article names sorted by their numbers (`01_02 …` before `01_10 …`), one chapter per leading number. The app menu plays no role in the PDF.
- Every chapter with a chapter cover (`srl-pdf-chapter-cover`) gets a `div.srl-chapter-navigation` at the start of its first article: a list of all these chapters with their cover titles and a `--current` item. It can serve as the running header. Chapters without a cover (e.g. cover and ToC, imprint and backcover) get none.
- Images are absolute imageservice URLs. `loading="lazy"`, `data-article-name` and `data-note-target` are removed.

The web export in `public/` (see [[Web App Rendering#content-files]]) is the web version of the same content. PDF-only articles and components are missing there, so it cannot replace a real PDF export.

## Layout components

### Column container

`pdf-column-container` lays its content out in columns.

- **Number of columns** (`pdf-column-count`): 2 (default) or 3 (`srl-pdf-columns-3`). It applies only to the container's own content; nested containers keep their own setting.
- **Column behaviour**: balanced or unbalanced, for either column count.
- Images directly inside use their **Width** in normal flow: Regular = 1 column, Wide = 2 columns on a row of its own, Full = the whole column frame.
- `pdf-columnbreak` and `pdf-pagebreak` reset the top margin of the following block (PDFreactor would keep it after a forced break).

### Placement container

`pdf-placement-container` goes directly inside a `pdf-column-container` and holds exactly one image. Add both components to designs that use it. **Page placement** puts the image at the top, bottom or one of the four corners of the page; with **In text flow**, or if the wrapper does not hold exactly one image, the content stays in normal flow.

| Image width | Two columns | Three columns |
|---|---|---|
| Regular | 1 | 1 |
| Wide | 2 | 2 |
| Full | 2 | 3 |

The image reaches the top or bottom trim edge. At a corner it also extends over the side margin, and the caption takes the remaining columns towards the centre. At the top or bottom, and for corners that span all columns, the caption sits below a top image or above a bottom image. The table applies only to placed images; Width works as usual outside the placement.

The script `PDFImageFloats` is needed (see the pipeline above). Projects with copied Livingdocs components must update their Image definition and add the placement component. The older `image-position-in-pdf` and `image-column-span-in-pdf` properties are no longer offered on Image (see [[Component Properties]]).

### Natural reading flow

**PDF reading order** → **Natural flow** on the column container (`srl-pdf-columns-flow-around-image`) lets the text run column by column around one inline Wide image: the first two columns continue below the image, an optional third column runs from top to bottom beside it. The image and its caption keep their position.

It needs two or three filled columns on the image page, exactly one inline Wide image and paragraphs before and after it. If anything is missing, a continuation frame shifts or text overflows, the standard layout is restored.

### Page reference color schemes

`invert-cover` on a `pdf-page-reference` (Normal, Black, White, Primary) sets the color of the page header, footer and running elements on the pages of that reference, e.g. white page numbers on a dark embedded page. It only works in the PDF; the editor keeps its normal look. `PDFPageReferenceColors` reads the `@page` rules from `?srl-page-rules`, because PDFreactor does not expose the user style sheets in `document.styleSheets`.

Customer builds extract the `@page` rules of the customer CSS automatically and prepend them to `custom.js`. Deploy the base `pdf.js` and the rebuilt customer `custom.js` together.

### ToC background and fallback images

- `pdf-toc-page` has an optional `background` image (A4 crop). It repeats on every page of a split ToC, including the page margins; the surrounding pages get no background.
- `pdf-page-reference` and `pdf-element-reference` have an optional `fallback-image` for web, Word, XHTML/XBRL and translate-plus. There the PDF include is removed and the image is shown; in the PDF the image is removed. The image keeps its ratio or uses one of the crops 1:1, 3:2, 4:3, 16:9 or A4.

## Script timing

- PDFreactor lays the document out, runs the scripts and renders the modified DOM. **Everything must run synchronously** in `DOMContentLoaded` or `load`. `setTimeout` and Promises run too late and are effectively ignored.
- Layout information (`ro.layout.getBoxDescriptions(el)`) is only available in `load`. `ro.layout.forceRelayout()` lays the document out again synchronously.

## Performance

- **Reading layout after any DOM change triggers a full relayout, once per read.** Read everything you need first (a compact snapshot: page index, left/right, lines), then change the DOM, then read again only after an explicit `forceRelayout()`. For page-side logic: read all sides first, then write all classes.
- A snapshot of all boxes of a large document can exhaust PDFreactor's memory. Keep it to the data you need, e.g. tables only down to `tr`.
- Moving DOM subtrees is expensive (roughly 0.3 ms per node). When splitting, move only what goes to later pages.
- Pure DOM changes without layout reads (replacing hidden elements, adding classes) are cheap. Run them first, before any layout-dependent script.
- Elements with `display: none` do not take part in the layout; replacing them does not shift anything.

## CSS and DOM support

- `:has()` is **not** supported. Set a class on the element instead (in the template or from the PDF script) and select on that.
- `leader('.')` works in `content`, e.g. for dotted ToC leaders up to the page number. Use `target-counter(attr(…), page)` for page references.
- `node.replaceWith(a, b)` with several nodes does not work. Replace with one node and insert the next with `after()`.
- PDFreactor-specific properties use the `-ro-` prefix. `-ro-truncate-margin-before-break` / `-after-break` only work inside `@page`.

## Page layout

- Use `@page :left` / `@page :right` with margin boxes (`@top-left-corner`, …).
- Page sizes come from `meta.pdf` in `srl.config.json` (`margin`, `image-quality`) and from `@page` (`-ro-media-size`, bleed, crop). Components can switch the page layout with the `pdf-page-layout` property (see [[Component Properties]]).
- Use `break-inside: avoid` on table rows and on cells with `rowspan` to keep spanning rows together.
- Split tall grid elements only between lines (text) or rows (tables). Clone the wrapper path and the table `colgroup`/`thead`, and mark continuations with a class.
- PDF-only components carry `data-remove-from-web|word|xhtml="complete"` (see [[Component Library#output-specific-markup]]).

### Running headers

- An element with `position: running(<name>)` leaves the flow and is shown with `content: element(<name>)` in a margin box.
- A page shows the first running element assigned on it, otherwise the last one from earlier pages. A running element keeps its value until the next one appears, so empty values must be explicit in the content (e.g. an empty subtitle).
- A pattern that works: keep the editable title/subtitle components hidden (`display: none`) and let a small script replace them, in document order, with one list element (`ul.srl-pdf-header` with `__title` / `__subtitle` items, empty values omitted). That list is the running element.
- Before deleting a component, check whether a PDF `@page` rule references it via `element(…)`.

## Testing locally

- Render with a PDFreactor Docker container and the debug configuration (`pdf-configuration-debug.xml`). With `appendLog`, the `console.log` output is appended to the PDF. Use it to find root causes instead of guessing.
- Build only the PDF without deleting the last full build: `npx srl build -t pdf --no-clean`.
- Without a licence, PDFreactor adds a watermark and an "Evaluation Version" page after page 1, which the page counter does not count. For spread checks, insert two blank pages at the start of the test export, so the info page sits between them and page 3 starts a spread. Keep a copy of the untouched export.

  ```html
  <body>
    <div class="srl-pdf-pagebreak" style="height: 1pt;"></div>
    <div class="srl-pdf-pagebreak" style="height: 1pt;"></div>
    …
  ```

- Render each experiment into its own PDF, compare spreads visually and diff the extracted text against the reference so no content is lost: `gs -sDEVICE=txtwrite -o out.txt report.pdf`. Large reports take minutes; run them in the background.
- State page-side rules concretely ("content on the side opposite the page number") and confirm them before changing code. "Inner/outer" is ambiguous when the evaluation page shifts the physical page numbers.
