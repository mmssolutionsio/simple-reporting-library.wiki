[English](PDF) · **Deutsch**

# PDF

Das PDF rendert **PDFreactor** aus dem HTML-Export von nswow. Das Projekt liefert das CSS und ein Skript.

## Pipeline

`src/entries/pdf.ts` ist der Einstieg des `pdf`-Builds. Er importiert alle PDF-Styles und startet die PDF-Skripte:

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

So sieht der Einstieg im Projekt-Skelett seit 1.0.58 aus. Ältere Projekte behalten ihre eigene `src/entries/pdf.ts`. Dort die neuen Imports und den `load`-Block ergänzen, um den Placement Container, den Lesefluss und die Farben der Seitenreferenzen zu nutzen.

`?srl-page-rules` verarbeitet das SRL-Vite-Plugin: Nach dem Kompilieren des SCSS liefert es nur die `@page`-Blöcke als String. Das vollständige Stylesheet bleibt in `pdf.css`, in `pdf.js` wird nichts dupliziert.

Das Ergebnis sind `.output/pdf/pdf.css` und `pdf.js`. Die PDFreactor-Konfiguration referenziert sie (`userStyleSheets`, `userScripts` mit `beforeDocumentScripts`). Kundenspezifische PDFs: siehe [[CLI|CLI-de#kunden-builds--c]].

## Helfer in `srl/pdf/`

| Helfer | Optionen | Wirkung |
|---|---|---|
| `PDFNestedContainers` | `selector` (Standard `.srl-nested-container`) | Setzt `<class>-first` / `<class>-last` an jeden Container, abhängig von der Komponentenklasse seines ersten/letzten Kindes (Layout-Wrapper wie `srl-grid` werden übersprungen). Die Regeln von `srl.spacer-component-margin` nutzen diese Klassen im PDF-Build. |
| `PDFNotes` | `noteClass` (kommagetrennte Selektoren) | Dieselbe first/last-Markierung für Notes-Gruppen; markiert die letzte Note pro Selektor mit `last-note`. |
| `PDFSetPageNumbers` | `tocItemClass`, `tocItemPageNumberClass` | Kopiert das `href` jedes Inhaltsverzeichnis-Eintrags nach `data-page-number` seines Seitenzahl-Elements. Das CSS zeigt die Seite dann mit `content: target-counter(attr(data-page-number), page)`. |
| `PDFImageFloats` | optionaler Callback, läuft nach dem Herauslösen der Wrapper | In `load` ausführen. Löst jeden aktiven `pdf-placement-container` aus seinem Column Container in den Seitenfluss, übernimmt Spaltenzahl und Spaltenabstand und setzt die Abstände zum Beschnitt aus den Seitenrändern. Ruft danach `PDFColumnReadingFlow` auf. Einen Callback übergeben, der `PDFNestedContainers` erneut ausführt, weil das Herauslösen die ersten/letzten Kinder ändert |
| `PDFColumnReadingFlow` | – | Wird von `PDFImageFloats` aufgerufen. Baut den natürlichen Lesefluss für Column Container mit `srl-pdf-columns-flow-around-image` |
| `PDFPageReferenceColors` | die kompilierten `@page`-Regeln (`?srl-page-rules`) | In `load` ausführen, nach `PDFImageFloats`. Überträgt das Farbschema einer `pdf-page-reference` (`invert-cover`) auf die Margin Boxes und Running Elements ihrer Seiten. Referenzen mit `pdf-hide-page-margin-boxes` werden übersprungen |
| `Awesomizr.js` | – | Hilfsbibliothek von PDFreactor |

## Dokumentstruktur

nswow schickt PDFreactor ein einziges HTML-Dokument mit dem ganzen Bericht. Mit diesen Klassen lassen sich Kapitel und Artikel in den PDF-Styles und -Skripten ansprechen:

- Kein Doctype. `pdf.css` und `pdf.js` stehen inline im Head, der Body hat die Klasse `pdf`.
- Das erste Element ist `p.srl-pdf-publication-title` mit dem Publikationsnamen aus den Einstellungen.
- Ein `div.srl-chapter.srl-<chapter name>` (`id="srl-chapter-id-<id>"`) pro Kapitel. Kapitelnamen werden nicht übersetzt: Die Klasse ist in jeder Sprache gleich (z. B. `srl-business-report`).
- Ein `div.srl-article.srl-<article name>` (`id="srl-article-id-<id>"`, `lang`) pro Artikel. Die Klasse ist der Artikelname in Kleinbuchstaben, Leerzeichen werden zu `_`, andere Satzzeichen entfallen (`05_06_14 Property, Plant and Equipment` → `srl-05_06_14_property_plant_and_equipment`).
- Artikel einer Kategorie bekommen zusätzlich `srl-category-<category page name>`. `PDFNotes` wählt die Notes darüber aus (`.srl-category-notes_group`).
- Die ids sind Livingdocs-Dokument-ids. Links auf andere Artikel werden zu `#srl-article-id-<id>` oder `#<anchor>`. Einträge im Inhaltsverzeichnis tragen die Ziel-id zusätzlich in `data-li-document-ref`.
- Die Reihenfolge folgt den nach ihren Nummern sortierten Artikelnamen (`01_02 …` vor `01_10 …`), ein Kapitel pro führender Nummer. Das App-Menü spielt im PDF keine Rolle.
- Jedes Kapitel mit Kapitel-Cover (`srl-pdf-chapter-cover`) bekommt am Anfang seines ersten Artikels ein `div.srl-chapter-navigation`: eine Liste aller dieser Kapitel mit ihren Cover-Titeln und einem `--current`-Eintrag. Sie kann als laufende Kopfzeile dienen. Kapitel ohne Cover (z. B. Cover und Inhaltsverzeichnis, Impressum und Rückseite) bekommen keine.
- Bilder sind absolute Imageservice-URLs. `loading="lazy"`, `data-article-name` und `data-note-target` werden entfernt.

Der Web-Export in `public/` (siehe [[Rendering in der Web-App|Web-App-Rendering-de#inhaltsdateien]]) ist die Web-Version desselben Inhalts. PDF-only-Artikel und -Komponenten fehlen dort, daher ersetzt er keinen echten PDF-Export.

## Layout-Komponenten

### Column Container

`pdf-column-container` setzt seinen Inhalt in Spalten.

- **Number of columns** (`pdf-column-count`): 2 (Standard) oder 3 (`srl-pdf-columns-3`). Gilt nur für den eigenen Inhalt des Containers; verschachtelte Container behalten ihre eigene Einstellung.
- **Column behaviour**: balanced oder unbalanced, für beide Spaltenzahlen.
- Bilder direkt darin nutzen im normalen Fluss ihre **Width**: Regular = 1 Spalte, Wide = 2 Spalten in einer eigenen Zeile, Full = der ganze Spaltenrahmen.
- `pdf-columnbreak` und `pdf-pagebreak` setzen den oberen Abstand des folgenden Blocks zurück (PDFreactor würde ihn nach einem erzwungenen Umbruch behalten).

### Placement Container

`pdf-placement-container` steht direkt in einem `pdf-column-container` und enthält genau ein Bild. Designs, die ihn nutzen, brauchen beide Komponenten. **Page placement** setzt das Bild oben, unten oder in eine der vier Ecken der Seite. Mit **In text flow**, oder wenn der Wrapper nicht genau ein Bild enthält, bleibt der Inhalt im normalen Fluss.

| Bildbreite | Zwei Spalten | Drei Spalten |
|---|---|---|
| Regular | 1 | 1 |
| Wide | 2 | 2 |
| Full | 2 | 3 |

Das Bild reicht bis zum oberen oder unteren Beschnitt. In einer Ecke reicht es zusätzlich über den seitlichen Rand, und die Bildunterschrift nimmt die übrigen Spalten zur Mitte hin ein. Oben oder unten, und bei Ecken über alle Spalten, steht die Bildunterschrift unter einem Bild oben oder über einem Bild unten. Die Tabelle gilt nur für platzierte Bilder; außerhalb der Platzierung wirkt Width wie gewohnt.

Das Skript `PDFImageFloats` ist nötig (siehe Pipeline oben). Projekte mit kopierten Livingdocs-Komponenten müssen ihre Image-Definition aktualisieren und die Placement-Komponente ergänzen. Die älteren Properties `image-position-in-pdf` und `image-column-span-in-pdf` bietet Image nicht mehr an (siehe [[Komponenten-Properties|Component-Properties-de]]).

### Natürlicher Lesefluss

**PDF reading order** → **Natural flow** am Column Container (`srl-pdf-columns-flow-around-image`) lässt den Text Spalte für Spalte um ein Inline-Bild mit Wide fließen: Die ersten zwei Spalten laufen unter dem Bild weiter, eine optionale dritte Spalte läuft daneben von oben nach unten. Bild und Bildunterschrift behalten ihre Position.

Voraussetzung sind zwei oder drei gefüllte Spalten auf der Bildseite, genau ein Inline-Bild mit Wide und Absätze davor und danach. Fehlt etwas, verschiebt sich ein Folgerahmen oder läuft Text über, wird das Standard-Layout wiederhergestellt.

### Farbschemata für Seitenreferenzen

`invert-cover` an einer `pdf-page-reference` (Normal, Black, White, Primary) setzt die Farbe von Kopfzeile, Fußzeile und Running Elements auf den Seiten dieser Referenz, z. B. weiße Seitenzahlen auf einer dunklen eingebetteten Seite. Das wirkt nur im PDF; der Editor behält sein normales Aussehen. `PDFPageReferenceColors` liest die `@page`-Regeln aus `?srl-page-rules`, weil PDFreactor die User-Stylesheets nicht in `document.styleSheets` bereitstellt.

Kunden-Builds ziehen die `@page`-Regeln aus dem Kunden-CSS automatisch heraus und stellen sie `custom.js` voran. Das Basis-`pdf.js` und das neu gebaute Kunden-`custom.js` zusammen deployen.

### Hintergrund im Inhaltsverzeichnis und Ersatzbilder

- `pdf-toc-page` hat ein optionales `background`-Bild (A4-Zuschnitt). Es wiederholt sich auf jeder Seite eines mehrseitigen Inhaltsverzeichnisses, einschließlich der Seitenränder; die umliegenden Seiten bekommen keinen Hintergrund.
- `pdf-page-reference` und `pdf-element-reference` haben ein optionales `fallback-image` für Web, Word, XHTML/XBRL und translate-plus. Dort wird das PDF-Include entfernt und das Bild angezeigt; im PDF wird das Bild entfernt. Das Bild behält sein Seitenverhältnis oder nutzt einen der Zuschnitte 1:1, 3:2, 4:3, 16:9 oder A4.

## Zeitpunkt der Skripte

- PDFreactor setzt das Dokument, führt die Skripte aus und rendert das geänderte DOM. **Alles muss synchron laufen**, in `DOMContentLoaded` oder `load`. `setTimeout` und Promises laufen zu spät und werden praktisch ignoriert.
- Layout-Informationen (`ro.layout.getBoxDescriptions(el)`) gibt es erst in `load`. `ro.layout.forceRelayout()` setzt das Dokument synchron neu.

## Performance

- **Layout lesen nach einer DOM-Änderung löst ein komplettes Relayout aus, einmal pro Lesezugriff.** Erst alles Nötige lesen (ein kompakter Snapshot: Seitenindex, links/rechts, Zeilen), dann das DOM ändern, dann erst nach einem ausdrücklichen `forceRelayout()` wieder lesen. Für Logik nach Seitenseite: erst alle Seiten lesen, dann alle Klassen schreiben.
- Ein Snapshot aller Boxen eines großen Dokuments kann den Speicher von PDFreactor erschöpfen. Nur die nötigen Daten erfassen, z. B. Tabellen nur bis `tr`.
- DOM-Teilbäume verschieben ist teuer (etwa 0,3 ms pro Knoten). Beim Aufteilen nur verschieben, was auf spätere Seiten kommt.
- Reine DOM-Änderungen ohne Layout-Lesen (versteckte Elemente ersetzen, Klassen setzen) sind günstig. Sie zuerst ausführen, vor jedem layoutabhängigen Skript.
- Elemente mit `display: none` nehmen nicht am Layout teil; sie zu ersetzen verschiebt nichts.

## CSS- und DOM-Unterstützung

- `:has()` wird **nicht** unterstützt. Stattdessen eine Klasse am Element setzen (im Template oder aus dem PDF-Skript) und darauf selektieren.
- `leader('.')` funktioniert in `content`, z. B. für gepunktete Linien im Inhaltsverzeichnis bis zur Seitenzahl. Für Seitenverweise `target-counter(attr(…), page)` verwenden.
- `node.replaceWith(a, b)` mit mehreren Knoten funktioniert nicht. Mit einem Knoten ersetzen und den nächsten mit `after()` einfügen.
- PDFreactor-spezifische Eigenschaften haben das Präfix `-ro-`. `-ro-truncate-margin-before-break` / `-after-break` wirken nur innerhalb von `@page`.

## Seitenlayout

- `@page :left` / `@page :right` mit Margin Boxes (`@top-left-corner`, …) verwenden.
- Seitengrößen kommen aus `meta.pdf` in `srl.config.json` (`margin`, `image-quality`) und aus `@page` (`-ro-media-size`, Anschnitt, Schnittmarken). Komponenten können das Seitenlayout mit der Property `pdf-page-layout` wechseln (siehe [[Komponenten-Properties|Component-Properties-de]]).
- `break-inside: avoid` an Tabellenzeilen und an Zellen mit `rowspan` setzen, damit zusammengehörige Zeilen beieinander bleiben.
- Hohe Grid-Elemente nur zwischen Zeilen (Text) oder Tabellenzeilen aufteilen. Den Wrapper-Pfad und `colgroup`/`thead` der Tabelle klonen und Fortsetzungen mit einer Klasse markieren.
- PDF-only-Komponenten tragen `data-remove-from-web|word|xhtml="complete"` (siehe [[Komponentenbibliothek|Component-Library-de#ausgabespezifisches-markup]]).

### Laufende Kopfzeilen

- Ein Element mit `position: running(<name>)` verlässt den Fluss und wird mit `content: element(<name>)` in einer Margin Box angezeigt.
- Eine Seite zeigt das erste auf ihr zugewiesene Running Element, sonst das letzte von früheren Seiten. Ein Running Element behält seinen Wert, bis das nächste erscheint. Leere Werte müssen deshalb ausdrücklich im Inhalt stehen (z. B. ein leerer Untertitel).
- Ein bewährtes Muster: Die editierbaren Titel-/Untertitel-Komponenten versteckt lassen (`display: none`) und von einem kleinen Skript in Dokumentreihenfolge durch ein einziges Listenelement ersetzen (`ul.srl-pdf-header` mit Einträgen `__title` / `__subtitle`, leere Werte weggelassen). Diese Liste ist das Running Element.
- Vor dem Löschen einer Komponente prüfen, ob eine PDF-`@page`-Regel sie über `element(…)` referenziert.

## Lokal testen

- Mit einem PDFreactor-Docker-Container und der Debug-Konfiguration (`pdf-configuration-debug.xml`) rendern. Mit `appendLog` wird die `console.log`-Ausgabe an das PDF angehängt. Damit Ursachen finden statt raten.
- Nur das PDF bauen, ohne den letzten vollständigen Build zu löschen: `npx srl build -t pdf --no-clean`.
- Ohne Lizenz fügt PDFreactor ein Wasserzeichen und nach Seite 1 eine Seite „Evaluation Version“ ein, die der Seitenzähler nicht mitzählt. Für Prüfungen von Doppelseiten zwei leere Seiten an den Anfang des Test-Exports setzen, sodass die Infoseite zwischen ihnen liegt und Seite 3 eine Doppelseite beginnt. Eine Kopie des unveränderten Exports aufbewahren.

  ```html
  <body>
    <div class="srl-pdf-pagebreak" style="height: 1pt;"></div>
    <div class="srl-pdf-pagebreak" style="height: 1pt;"></div>
    …
  ```

- Jedes Experiment in ein eigenes PDF rendern, Doppelseiten visuell vergleichen und den extrahierten Text mit der Referenz diffen, damit kein Inhalt verloren geht: `gs -sDEVICE=txtwrite -o out.txt report.pdf`. Große Berichte brauchen Minuten; im Hintergrund laufen lassen.
- Regeln zur Seitenseite konkret formulieren („Inhalt auf der Seite gegenüber der Seitenzahl“) und bestätigen lassen, bevor Code geändert wird. „Innen/außen“ ist mehrdeutig, wenn die Evaluation-Seite die physischen Seitenzahlen verschiebt.
