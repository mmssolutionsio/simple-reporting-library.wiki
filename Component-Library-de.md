[English](Component-Library) · **Deutsch**

# Komponentenbibliothek

Das Paket liefert fertige Livingdocs-Komponenten in `livingdocs/` mit. Mit ✅ markierte Komponenten installiert `srl init` automatisch. Alle anderen lassen sich später hinzufügen:

```bash
npx srl add components   # einzelne Komponenten wählen
npx srl add groups       # ganze Gruppen hinzufügen
```

Gemeinsame Properties (Spalte **Properties**) sind unter [[Komponenten-Properties|Component-Properties-de]] beschrieben.

---

## Titles (`010.Titles`) ✅

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `title-h1` | Title (h1) | `h1-as`, `width-reduced`, `pdf-spacer` | |
| `title-h2` | Title (h2) | `h2-as`, `width-reduced`, `pdf-spacer` | Optionale Nummer (max. 2 Zeichen empfohlen) |
| `title-h3` | Title (h3) | `h3-as`, `width-reduced`, `pdf-spacer` | Optionale Nummer (max. 4 Zeichen) |
| `title-h4` | Title (h4) | `h4-as`, `width-reduced`, `pdf-spacer` | Optionale Nummer (max. 6 Zeichen) |
| `title-h5` | Title (h5) | `h5-as`, `width-reduced`, `pdf-spacer` | |
| `title-h6` | Title (h6) | `width-reduced`, `pdf-spacer` | |

Die Property `hX-as` behält die semantische Überschriftenebene, verwendet aber das Styling einer niedrigeren Ebene („Styling from title h3“ …).

## Extended Headings (`011.Extended_Headings`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `heading-level-7` | Heading level 7 | `width-reduced`, `pdf-spacer` | Semantisch nicht empfohlen |
| `heading-level-8` | Heading level 8 | `width-reduced`, `pdf-spacer` | Semantisch nicht empfohlen |
| `heading-level-9` | Heading level 9 | `width-reduced`, `pdf-spacer` | Semantisch nicht empfohlen |

## Text (`020.Text`) ✅ (außer `paragraph-strong`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `lead` | Lead | `pdf-spacer` | Max. 325 Zeichen empfohlen |
| `paragraph` | Paragraph | `pdf-spacer` | |
| `paragraph-strong` | Paragraph (strong) | `pdf-spacer` | Standardmäßig nicht installiert |
| `link` | Link | `pdf-spacer` | Schalter „Show paragraph“; Linktext ist reiner Text |
| `quote` | Quote | `width-reduced`, `pdf-spacer`, `hide-quote-characters` | Anführungszeichen kommen aus `meta.quote` in `srl.config.json` |
| `quote-with-portrait` | Quote with image | `portrait-borders`, `width-reduced`, `pdf-spacer`, `hide-quote-characters` | Porträt 1:1 |
| `footnote-container` | Footnote container | `pdf-spacer` | Nimmt nur `footnote-item` auf |
| `footnote-item` | Footnote item | | Nur in `footnote-container` |

## Lists (`030.Lists`) ✅

| Komponente | Label | Erlaubte Kinder |
|---|---|---|
| `unordered-list` | List (unordered) | `list-item-unordered-list` |
| `ordered-list` | List (numeric) | `list-item-ordered-list` |
| `alphanumeric-list` | List (alphanumeric) | `list-item-alphanumeric-list` |
| `list-item-*` | List item | – |

- Jede Liste hat die Property `pdf-spacer`.
- Jeder Listeneintrag hat den Schalter **Add nested list container**, der eine Unterliste desselben Typs anlegt.
- Im Editor legt Enter in einer Liste einen neuen Listeneintrag des passenden Typs an.

## Media (`040.Media`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `table` ✅ | Table (finance plus) | `pdf-padding`, `pdf-font-size`, `width-reduced`, `pdf-spacer` | Der Inhalt kommt vom Service **nswow-table** (`doc-include`). In der App gerendert von `table.vue` (`SrlLdTable`, inkl. Unterkomponenten für Download und Responsive). |
| `image` ✅ | Image | `width-all`, `pdf-spacer` | Schalter: Alt-Text, separates Mobilbild, Bildunterschrift |
| `video` ✅ | Video | `showVideoLink`, `width-all`, `pdf-spacer` | Vorschaubild 16:9; `video.vue`. `showVideoLink` gibt im PDF einen Link zum Video aus. |
| `interactive-element` | Interactive element | `width-reduced`, `pdf-spacer` | Freies HTML (z. B. Chart-iframe) im Web, separates Bild für das PDF |

## Buttons (`060.Buttons`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `button-container` | Button container | | Nimmt nur `button` auf |
| `button` | Button | `icon` | Nur in `button-container`; Text ist reiner Text |

## Container (`070.Container`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `aside-content-container` | Aside content container | `sticky`, `pdf-spacer` | Seitenspalte (nur `paragraph` und `link`) neben einem Hauptinhaltsbereich. `sticky` hält die Seitenspalte beim Scrollen sichtbar. |
| `columns-container` | Layout column container | `width-reduced`, `vertical-alignment`, `pdf-spacer` | Standardmäßig 2 Spalten; Schalter für Spalte 3 und 4 |
| `background-container` | Background container | `background-color` | Farbiger Abschnitt |

## CV (`080.CV`) ✅

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `cv` | CV | `portrait-borders`, `pdf-spacer` | Porträt 1:1 |
| `cv-time-span` | CV time span | | |

## Signatures (`090.Signatures`) ✅

| Komponente | Label | Hinweise |
|---|---|---|
| `signature-container` | Signature container | Startet mit zwei `signature-item`s; `pdf-spacer` |
| `signature-item` | Signature item | Name, Position (reiner Text) und optionales Bild |

## Misc (`100.Misc`)

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `anchor` ✅ | Anchor | | Sprungmarke; Text ist reiner Text |
| `accordion` | Accordion | `pdf-spacer` | Kopfzeile nimmt `title-h2` … `title-h6` auf; `accordion.vue` |

## PDF (`110.PDF`)

Komponenten nur für das PDF. Die meisten werden aus der Web-, Word- und XHTML-Ausgabe entfernt. Die Layout-Optionen sind unter [[PDF|PDF-de#layout-komponenten]] beschrieben.

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `pdf-page-reference` | PDF page reference | `pdf-hide-page-margin-boxes`, `invert-cover` | Bettet über den Service **nswow-pdf** eine ganze PDF-Seite ein. `invert-cover` färbt Kopfzeile, Fußzeile und Running Elements auf dieser Seite. Optionales `fallback-image` für die anderen Ausgaben |
| `pdf-element-reference` | PDF element reference | `pdf-spacer-before`, `pdf-spacer-after` | Bettet über **nswow-pdf** ein PDF-Element ein. Optionales `fallback-image` für die anderen Ausgaben |
| `pdf-pagebreak` ✅ | PDF page break | | |
| `pdf-columnbreak` | PDF column break | | Nur in `pdf-column-container` |
| `pdf-column-container` | PDF column container | `pdf-column-count`, `column-behaviour`, `pdf-column-reading-order`, `width-reduced` | 2 oder 3 Spalten, ausgeglichen oder nicht ausgeglichen; optional natürlicher Lesefluss um ein breites Bild |
| `pdf-placement-container` | PDF placement container | `pdf-page-placement` | Nur direkt in `pdf-column-container`, enthält ein `image`. Platziert es oben, unten oder in einer Ecke der Seite |
| `pdf-cover` ✅ | PDF cover | `invert-cover`, `pdf-page-layout` | Schalter: Logo, Haupttitel, Untertitel; Titelbild A4 |
| `pdf-chapter-cover` | PDF chapter cover | | |
| `pdf-landscape-container` | PDF landscape container | `page-size` | Seiten im Querformat (A4 oder A3) |
| `pdf-publication-title` ✅ | PDF publication title | | |
| `pdf-chapter-title` ✅ | PDF chapter title | | |
| `pdf-chapter-navigation-container` | PDF chapter navigation container | | Nimmt nur `pdf-chapter-navigation-item` auf |
| `pdf-chapter-navigation-item` | PDF chapter navigation item | `pdf-chapter-navigation-item-current` | Markiert das aktuelle Kapitel |
| `pdf-toc-page` ✅ | ToC page | `pdf-hide-page-margin-boxes`, `toc-page-type` | Nimmt `pdf-toc-item-title`, `pdf-toc-item`, `pdf-pagebreak` auf; Typ „Main ToC“ oder Standard. Optionales A4-Bild `background` auf jeder Seite des Inhaltsverzeichnisses |
| `pdf-toc-item-title` ✅ | ToC item title | | Nur in `pdf-toc-page` |
| `pdf-toc-item` ✅ | ToC item | `toc-title` | Nummer + Text; `toc-title` stylt den Eintrag als Titel |

## Startpage (`120.Startpage`)

Komponenten für eine Startseite. Sie werden aus PDF, Word und XHTML entfernt.

| Komponente | Label | Properties | Hinweise |
|---|---|---|---|
| `hero-video` | Hero video | `font-color` | Freies HTML-Video + h1-Titel |
| `teaser-title-image-quote` | Teaser title/image/quote | `icon` | |
| `teaser-quote` | Teaser quote | `icon`, `reverse`, `hide-quote-characters`, `font-color` | Separates Mobilbild (393:702) |
| `teaser` | Teaser | `icon`, `reverse` | Bild 16:9, separates Mobilbild |

## Hosting Components (`130.Hosting_Components`) ✅

Komponenten nur für das Web, gerendert von Vue. Der Editor zeigt einen Platzhalter. Sie werden aus PDF, Word und XHTML entfernt.

| Komponente | Label | Vue-Komponente | Hinweise |
|---|---|---|---|
| `download-center` | Download center | `download-center.vue` | Listet die Downloads des Berichts (aus `useDownloads()`), gruppiert nach Abschnittstiteln, verlinkt auf `./downloads/<locale>/…` |
| `search` | Search | `search.vue`, `searchHighlightOnTarget.vue` | Volltextsuche mit automatischer Suche und „more results“; hebt den Treffer auf der Zielseite hervor |

---

## Ausgabespezifisches Markup

Das HTML der Komponenten verwendet Attribute, die steuern, was in jedem Ausgabeformat erhalten bleibt:

| Attribut | Ausgabe |
|---|---|
| `data-remove-from-web` | Web-App |
| `data-remove-from-pdf` | PDF |
| `data-remove-from-word` | Word |
| `data-remove-from-xhtml` | XBRL/XHTML |
| `data-remove-from-translate-plus` | Übersetzungsexport |

Werte:
- `complete` entfernt das Element samt Inhalt.
- `transient` entfernt nur das Element selbst und behält seine Kinder (für Wrapper).

Jede Ausgabe wendet nur ihr eigenes Attribut an, die anderen bleiben in ihrem HTML (das PDF-Dokument enthält weiterhin `data-remove-from-web`, `-word` und `-xhtml`).

`data-replace-tag="div"` ersetzt beim Export ein Custom Element wie `<srl-ld-table>` durch ein `div`. nswow wendet es für das PDF und das XHTML an, nicht für die Web-App, die das Element `<srl-ld-…>` als Vue-Komponente rendert.

Custom Elements wie `<srl-ld-table>`, `<srl-ld-search>` oder `<srl-ld-download-center>` werden in der App von der passenden globalen Vue-Komponente gerendert (`SrlLd<Name>`, siehe [[Komponenten|Components-de#vue-komponenten]]).

> Jedes Element `<srl-ld-…>` braucht `data-replace-tag`, außer es wird mit `data-remove-from-xhtml` aus dem XHTML entfernt. Sonst wird die XHTML-Ausgabe inkonsistent.
