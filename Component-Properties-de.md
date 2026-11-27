[English](Component-Properties) · **Deutsch**

# Komponenten-Properties

Properties sind Optionen im Livingdocs-Editor. Jede setzt eine CSS-Klasse an der Komponente. Eine Komponente referenziert Properties über ihren Namen in ihrer `ld-conf.json`:

```json
{ "name": "quote", "label": "Quote", "properties": ["width-reduced", "pdf-spacer", "hide-quote-characters"] }
```

Properties werden in `properties.json` (oder `.js`/`.ts`) an einer von zwei Stellen definiert:
- **Gemeinsam:** `livingdocs/999.Properties/<name>/` – für alle Komponenten verfügbar
- **Komponentenspezifisch:** im Komponentenordner selbst

Typen:
- `select` – Dropdown; eine Option ohne `value` bedeutet „keine Klasse“
- `option` – Checkbox, die eine Klasse setzt

Regeln:
- `properties.js` / `properties.ts` brauchen einen `default`-Export.
- Alle Property-Dateien aller Ordner werden zu **einer** Map zusammengeführt. Die Schlüssel müssen im ganzen Projekt eindeutig sein; ein doppelter Schlüssel ersetzt den früheren stillschweigend.
- Der Design-Validator schlägt fehl bei Properties, die eine Komponente in `ld-conf.json` aufführt, die aber nirgends deklariert sind, und warnt bei deklarierten Properties, die keine Komponente verwendet.
- Property-Werte sind CSS-Klassen am Root der Komponente. Sie im Ordner `scss/` der gemeinsamen Property oder in der Komponente stylen.
- Eine Property mit **demselben Schlüssel** von `option` auf `select` umzustellen und den alten Wert als eine der Optionen zu behalten, lief in Livingdocs ohne Fehler (einmal getestet). Bestehende Dokumente behalten ihre Klasse.

## Gemeinsame Properties (`999.Properties`)

| Ordner | Property | Label | Typ | Optionen |
|---|---|---|---|---|
| `alignment` | `horizontal-alignment` | Horizontal alignment | select | left, center, right |
| `alignment` | `vertical-alignment` | Vertical alignment | select | top, center, bottom |
| `background-color` | `background-color` | Background color | select | None, Primary, Secondary, Tertiary |
| `font-color` | `font-color` | Font color | select | Default, white |
| `grid` | `width-all` | Width | select | Regular, Wide, Full |
| `grid` | `width-reduced` | Width | select | Regular, Wide |
| `hide-quote-characters` | `hide-quote-characters` | Hide quote characters before and after | option | |
| `icon` | `icon` | Icon | select | None, Arrow right, Download |
| `image-column-span-in-pdf` | `image-column-span-in-pdf` | Image column span in PDF | select | Veraltet, siehe unten |
| `image-position-in-pdf` | `image-position-in-pdf` | Image position in PDF | select | Veraltet, siehe unten |
| `invert-cover` | `invert-cover` | Font color scheme | select | Normal, Black, White, Primary. Verwendet von `pdf-cover` (Titelfarben) und `pdf-page-reference` (Kopfzeile, Fußzeile und Running Elements dieser Seite, nur PDF) |
| `pdf-page-layouts` | `pdf-page-layout` | PDF page layout | select | A4 portrait (default), A4 landscape, A3 landscape |
| `pdf-page-layouts` | `pdf-hide-page-margin-boxes` | Hide page margin boxes | option | Blendet Kopf- und Fußzeile auf der PDF-Seite aus |
| `pdf-spacer` | `pdf-spacer` | PDF spacer (please use with caution) | select | Default, XXS 1pt, XS 2pt, S 4pt, M 8pt, L 16pt, XL 32pt, XXL 48pt |
| `pdf-spacer` | `pdf-spacer-before` / `pdf-spacer-after` | PDF spacer before / after | select | gleiche Skala |
| `portrait-borders` | `portrait-borders` | Portrait border type | select | Circle (default), Square |
| `reverse` | `reverse` | Reverse | option | Tauscht die Seite von Bild und Text |

## Komponentenspezifische Properties

| Komponente | Property | Label | Optionen |
|---|---|---|---|
| `title-h1` … `title-h5` | `h1-as` … `h5-as` | Title styling | Default, Styling einer niedrigeren Titelebene |
| `table` | `pdf-padding` | PDF padding | Normal, Tiny, Small (Werte aus `meta.table.padding`) |
| `table` | `pdf-font-size` | PDF font-size | Normal, Small |
| `video` | `showVideoLink` | Enable video link for PDF | option |
| `aside-content-container` | `sticky` | Sticky aside column | option |
| `pdf-column-container` | `pdf-column-count` | Number of columns | 2 columns (default), 3 columns (`srl-pdf-columns-3`) |
| `pdf-column-container` | `column-behaviour` | Column behaviour | Balanced, Unbalanced |
| `pdf-column-container` | `pdf-column-reading-order` | PDF reading order | Standard, Natural flow (`srl-pdf-columns-flow-around-image`) |
| `pdf-placement-container` | `pdf-page-placement` | Page placement | In text flow, Top, Bottom, Top left, Top right, Bottom left, Bottom right |
| `pdf-landscape-container` | `page-size` | Page size | A4 (default), A3 |
| `pdf-chapter-navigation-item` | `pdf-chapter-navigation-item-current` | Is current navigation item | option |
| `pdf-toc-page` | `toc-page-type` | ToC page type | Default, Main ToC |
| `pdf-toc-item` | `toc-title` | Show as title | option |

`invert-cover` ist in 1.0.58 von `pdf-cover` nach `999.Properties/invert-cover` umgezogen; der Schlüssel ist gleich geblieben, bestehende Dokumente behalten also ihre Klasse.

`image-position-in-pdf` und `image-column-span-in-pdf` werden mit den Basiskomponenten installiert, die Komponente Image bietet sie aber nicht mehr an. Sie halten nur bereits gerendertes Markup mit den alten Klassen funktionsfähig. Für neue Layouts den `pdf-placement-container` verwenden (siehe [[PDF|PDF-de#layout-komponenten]]).
