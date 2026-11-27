[English](Example-Multi-Channel-Accordion) · **Deutsch**

# Beispiel: Multi-Channel-Akkordeon

Die Komponente `accordion` (`livingdocs/100.Misc/020.accordion/`) zeigt, wie die Redaktion **eine** Struktur im Editor bekommt, die in jedem Ausgabekanal zu völlig anderem Markup wird:

| Kanal | Ergebnis |
|---|---|
| Editor | Akkordeon-Optik: Kopfleiste mit Überschrift, Icon und darunter der Inhaltsbereich |
| Web-App | Interaktives, barrierefreies Akkordeon aus Vue (Button, `aria-expanded`, Tastatur- und Fokussteuerung, Deep Links) |
| PDF, Word, XHTML | Gar kein Akkordeon: Überschrift und Inhalt folgen aufeinander, als hätte die Redaktion sie ohne Wrapper gesetzt. Der Inhalt ist immer sichtbar. |

Das Werkzeug dafür ist das Attribut `data-remove-from-<target>` an fast jedem Element des Templates (siehe [[Komponentenbibliothek|Component-Library-de#ausgabespezifisches-markup]]).

```mermaid
flowchart LR
  E["Editor-Template<br/>Root + 5 Wrapper-divs + Icon<br/>+ template-header + template-content"]
  E -->|Web-Export| W["srl-ld-accordion<br/>+ template-header + template-content"]
  W -->|"prepareHtmlContent + accordion.vue"| A["Vue-Akkordeon<br/>h2 > button, versteckter Inhalt"]
  E -->|pdf / word / xhtml Export| P["h2 + Inhalt<br/>(ohne Wrapper)"]
```

## Dateien

| Datei | Zweck |
|---|---|
| `accordion.html` | Editor-Template mit den Attributen pro Kanal |
| `ld-conf.json` | Zwei Container: `header` (nur `title-h2` … `title-h6`, Standard `title-h2`) und `content` (Standard `paragraph`); Property `pdf-spacer` |
| `accordion.vue` | Rendering von `<srl-ld-accordion>` in der Web-App |
| `scss/editor.scss` | Lässt die Custom Elements `template-header` und `template-content` im Editor wie Blöcke wirken |

Die App nutzt die SRL-Laufzeitkomponenten `SrlCategoryAccordion`, `SrlCategoryAccordionToggle` und `SrlCategoryAccordionContent` (`.srl/components/Srl/Category/`). Die visuellen Styles von `.srl-category-accordion…` liegen im globalen SCSS des Projekts (im Dev-Projekt der Bibliothek: `dev/src/assets/scss/components/accordion.scss`).

## Das Template

```html
<srl-ld-accordion class="srl-category-accordion srl-category-accordion--category"
  data-remove-from-pdf="transient"
  data-remove-from-word="transient"
  data-remove-from-xhtml="transient"
>
  <div class="srl-category-accordion__inner"
    data-remove-from-web="transient" data-remove-from-pdf="transient"
    data-remove-from-word="transient" data-remove-from-xhtml="transient">
    <div class="srl-category-accordion__inner-head" …all four transient…>
      <div class="srl-category-accordion__head" …all four transient…>
        <div class="srl-category-accordion__head--btn" …all four transient…>
          <template-header doc-container="header"
            data-remove-from-pdf="transient"
            data-remove-from-word="transient"
            data-remove-from-xhtml="transient"
          ></template-header>
          <span class="srl-category-accordion__icon"
            data-remove-from-web="complete" data-remove-from-pdf="complete"
            data-remove-from-word="complete" data-remove-from-xhtml="complete"
          ></span>
        </div>
      </div>
    </div>
    <div class="srl-category-accordion__content" …all four transient…>
      <template-content class="srl-category-accordion__content-inner" doc-container="content"
        data-remove-from-pdf="transient"
        data-remove-from-word="transient"
        data-remove-from-xhtml="transient"
      ></template-content>
    </div>
  </div>
</srl-ld-accordion>
```

(`…all four transient…` steht für die vier Attribute `data-remove-from-web|pdf|word|xhtml="transient"`.)

### Was wo bleibt

| Element | Editor | Web | PDF | Word | XHTML |
|---|---|---|---|---|---|
| `<srl-ld-accordion>` (Root) | ✅ | ✅ → `accordion.vue` | transient | transient | transient |
| `__inner`, `__inner-head`, `__head`, `__head--btn`, `__content` | ✅ | transient | transient | transient | transient |
| `<template-header>` | ✅ Container | ✅ → Slot `#header` | transient | transient | transient |
| `<template-content>` | ✅ Container | ✅ → Slot `#content` | transient | transient | transient |
| `__icon` | ✅ | complete | complete | complete | complete |
| Inhalt der Container (Überschrift, Absätze …) | ✅ | ✅ | ✅ | ✅ | ✅ |

Die Tabelle in drei Schichten lesen:

1. **Gerüst nur für den Editor.** Die fünf Wrapper-divs und das Icon gibt es nur, damit das Akkordeon im Editor wie ein Akkordeon aussieht. Sie tragen dieselben BEM-Klassen wie die Vue-Ausgabe, sodass im Editor und in der App dieselben Styles von `.srl-category-accordion…` greifen.
2. **Das Web-Gerüst.** Der Web-Export behält genau das, was `accordion.vue` braucht: das Custom Element und die zwei Wrapper `template-<name>`, die zu benannten Slots werden.
3. **Der Inhalt.** Die Komponenten in den Containern werden nie angefasst. In PDF, Word und XHTML bleiben nur sie übrig.

Das Icon ist leer, daher ist `complete` unbedenklich. Jedes Element, das einen `doc-container` oder `doc-editable` enthält, muss `transient` sein, sonst verschwindet der Inhalt aus dem Editor mit ihm.

## Beispiel

Die Redaktion setzt ein Akkordeon und behält im Header das Standard-`title-h2` (Nummer `1`, Text `Risks`). In den Inhalt kommen zwei Absätze.

### Web-Export

Vereinfachtes HTML, das die App erhält (Livingdocs-Attribute weggelassen):

```html
<srl-ld-accordion class="srl-category-accordion srl-category-accordion--category">
  <template-header>
    <h2 class="srl-grid srl-title-h2 srl-margin-group-title-h2 srl-linkable">
      <span class="srl-grid__inner srl-title-h2__number-text-container">
        <span class="srl-title-h2__number">1</span>
        <span class="srl-title-h2__text">Risks</span>
      </span>
    </h2>
  </template-header>
  <template-content class="srl-category-accordion__content-inner">
    <p class="srl-paragraph">First paragraph …</p>
    <p class="srl-paragraph">Second paragraph …</p>
  </template-content>
</srl-ld-accordion>
```

`prepareHtmlContent()` macht aus `<template-header>` ein `<template #header>` und aus `<template-content>` ein `<template class="…" #content>` (siehe [[Rendering in der Web-App|Web-App-Rendering-de#von-html-zu-vue]]). `<srl-ld-accordion>` wird zu `accordion.vue` aufgelöst.

### Was `accordion.vue` macht

1. **Erkennt die Überschrift.** Der erste Knoten des Slots `header` muss `h1` … `h6` sein. Die Nummer der Überschrift ergibt `level = n - 2` (`h2` → 0, `h3` → 1 …). Der Root bekommt den Modifier `srl-category-accordion--level-<level>`, und der Toggle rendert wieder `h<level + 2>`, damit die Gliederung des Dokuments erhalten bleibt.
2. **Baut die Überschrift neu.** Innerhalb eines `…__number-text-container` bekommt das Nummern-Span die Klasse `srl-category-accordion__head-number` und das Text-Span `srl-category-accordion__head-text`. Ohne diesen Container wird das erste Kind der Überschrift zum Text. Alle anderen Klassen der ursprünglichen Überschrift (`srl-grid`, `srl-margin-group-…`, `srl-linkable`, die Styling-Klassen von `h2-as`) entfallen.
3. **Packt sie in die Laufzeitkomponenten.** `SrlCategoryAccordion` hält den Zustand, `SrlCategoryAccordionToggle` rendert Überschrift + Button, `SrlCategoryAccordionContent` rendert den aufklappbaren Bereich.
4. **Fällt zurück.** Beginnt der Header-Slot nicht mit einer Überschrift, rendert die Komponente Header- und Content-Slot nacheinander, ohne Akkordeon.

### Gerendertes DOM in der App

```html
<div tabindex="-1" class="srl-category-accordion srl-category-accordion--category srl-category-accordion--level-0">
  <div class="srl-category-accordion__inner">
    <div class="srl-category-accordion__inner-head">
      <h2 class="srl-title-h2 srl-category-accordion__head">
        <button type="button" class="srl-category-accordion__head--btn"
                aria-expanded="false" aria-controls="v-0">
          <span class="srl-category-accordion__head-number">1</span>
          <span class="srl-category-accordion__head-text">Risks</span>
          <span class="srl-category-accordion__icon"></span>
        </button>
      </h2>
    </div>
    <div id="v-0" hidden tabindex="-1" class="srl-category-accordion__content">
      <div class="srl-category-accordion__content-inner">
        <p class="srl-paragraph">First paragraph …</p>
        <p class="srl-paragraph">Second paragraph …</p>
      </div>
    </div>
  </div>
</div>
```

Verhalten der Laufzeitkomponenten:

- Der Button klappt den Inhalt auf und zu (`hidden`, `aria-expanded`). `Esc` im Inhalt schließt ihn und setzt den Fokus zurück auf den Button.
- Fokussierbare Elemente in einem geschlossenen Akkordeon bekommen `tabindex="-1"`, damit Tastaturnutzer nicht in versteckten Inhalt tabben.
- **Deep Links:** Passt der URL-Hash zur `id` des Akkordeons oder eines Elements darin, öffnet sich das Akkordeon beim Laden. Bei einem Ziel innerhalb des Akkordeons wird außerdem das erste solche Akkordeon der Seite in den sichtbaren Bereich gescrollt.

### PDF, Word und XHTML

Alles außer dem Inhalt ist weg:

```html
<h2 class="srl-grid srl-title-h2 srl-margin-group-title-h2 srl-linkable">
  <span class="srl-grid__inner srl-title-h2__number-text-container">
    <span class="srl-title-h2__number">1</span>
    <span class="srl-title-h2__text">Risks</span>
  </span>
</h2>
<p class="srl-paragraph">First paragraph …</p>
<p class="srl-paragraph">Second paragraph …</p>
```

Das ist dasselbe Markup wie ein `title-h2` und zwei Absätze direkt im Artikel. Das PDF nutzt die normalen Styles für Titel und Absatz und druckt den Inhalt vollständig. Weil der Root aus dem XHTML entfernt wird, braucht `<srl-ld-accordion>` kein `data-replace-tag`.

Das Template hat kein `data-remove-from-translate-plus`, daher behält der Übersetzungsexport die komplette Struktur.

## Stolperfallen

- **Properties am Root kommen nicht in PDF, Word oder XHTML an.** Livingdocs schreibt Property-Klassen an den Root der Komponente, und der Root wird dort transient entfernt. In der PDF-Ausgabe prüfen, ob eine Klasse wie `pdf-spacer` ankommt, bevor man sich darauf verlässt.
- **Styling-Optionen der Überschrift gehen in der App verloren.** `accordion.vue` ersetzt die Überschrift und behält nur die Spans für Nummer und Text. `h2-as` und ähnliche Klassen wirken deshalb nur im Editor und in den Druckkanälen.
- **Nur eine Überschrift im Header.** `accordion.vue` liest nur den ersten Knoten des Header-Slots. `allowedChildren` in `ld-conf.json` beschränkt den Container auf Titel; das so lassen.
- **Whitespace.** Die Vue-Komponente erwartet die Überschrift als ersten Slot-Knoten und die Spans für Nummer/Text als Element-Kinder. Das funktioniert, weil der Design-Build und Vue Whitespace zwischen Tags entfernen (siehe [[Komponenten|Components-de#templates]]).

## Muster für eigene Komponenten

1. Das Editor-Markup für die Optik im Editor bauen. Wrapper, die nur dem Editor dienen, für alle Kanäle `transient` markieren.
2. Im Web-Export nur das Custom Element (`<srl-ld-…>`) und die Wrapper `template-<name>` behalten, die die Vue-Komponente als Slots braucht.
3. Dekorative Elemente ohne Inhalt (Icons, Trennlinien) mit `complete` entfernen.
4. `complete` nie an einem Element verwenden, das einen `doc-container` oder `doc-editable` enthält.
5. Kanäle ohne Interaktion auf den reinen Inhalt zurückfallen lassen: Root und alle Wrapper in PDF, Word und XHTML `transient` entfernen.
6. Im Editor-Markup und in der Vue-Ausgabe dieselben BEM-Klassen verwenden, damit ein Stylesheet beide bedient.
7. Der Vue-Komponente einen Fallback für Inhalt geben, den sie nicht erwartet.
