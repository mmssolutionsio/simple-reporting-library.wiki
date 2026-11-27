[English](SCSS-Placeholders) · **Deutsch**

# SCSS-Platzhalter

Platzhalter (`%name`) sind wiederverwendbare Regelsätze, die mit `@extend` angewendet werden. Anders als Mixins duplizieren sie kein CSS: Alle Selektoren, die einen Platzhalter erweitern, werden in einer Regel zusammengefasst.

Sie liegen im Projekt unter **`src/assets/scss/placeholders/`**. `srl init` kopiert sie dorthin, sie dürfen geändert werden. Alle Dateien in diesem Ordner werden automatisch über `srl/index.scss` geladen, daher reicht `@use 'srl'`:

```scss
@use 'srl';

.srl-my-component {
  @extend %srl-grid-base;

  &__inner {
    @extend %srl-regular-width;
  }
}
```

`srl/index.scss` lädt jede Platzhalter-Datei mit `@use … as <alias>`, leitet sie aber nicht weiter (`@forward`). Nach `@use 'srl'` sind deshalb nur die **`%placeholders`** verfügbar. **Mixins, Funktionen und Variablen aus einer Platzhalter-Datei sind nicht als `srl.…` verfügbar**: Die Datei dort, wo sie gebraucht werden, direkt mit `@use` laden (siehe [Breakout-Grid](#breakout-grid-breakout-gridscss)).

Eigene Platzhalter-Dateien können in den Ordner gelegt werden; sie werden automatisch erkannt. Für gemeinsam genutzte das Präfix `%srl-` beibehalten. Platzhalter wirken nur innerhalb derselben Ausgabe (`@extend` reicht nicht über getrennt kompilierte Dateien hinweg). Für Komponenten-SCSS passt das, weil alle Komponentendateien eines Targets zusammen kompiliert werden.

Die meisten Grid-Platzhalter enthalten eigenen Code für jede Ausgabe: CSS Grid für App/Editor, Flex-Breiten für PDF, feste Spalten für XBRL und einen einfachen Block für Word.

---

## Grid (`grid.scss`)

### Basis

| Platzhalter | Verwendung |
|---|---|
| `%srl-grid-base` | Äußeres Element einer Komponente: Container-Breite + 12-Spalten-Grid (PDF: Flex-Spalte, Word: Block) |
| `%srl-grid-reset` | Entfernt das Grid von einem verschachtelten Element (kein Padding/Margin, volle Breite, Block) |
| `%srl-trim-margins` | Erstes/letztes Kind ohne äußeren Abstand |

### Inhaltsbreiten

![Breiten-Platzhalter im Desktop-Grid](images/grid-widths.svg)


Auf das innere Element einer Komponente innerhalb von `%srl-grid-base` anwenden:

| Platzhalter | Desktop (12 Spalten) | Tablet quer | Tablet hoch | Mobile | PDF | XBRL |
|---|---|---|---|---|---|---|
| `%srl-regular-width` | 6, Offset 3 | 8, Offset 2 | 8 | 4 | 6 Spalten | 6, Offset 3 |
| `%srl-wide-width` | 12 | 12 | 8 | 4 | 8 Spalten | 12 |
| `%srl-aside-width` | 2, Offset 1 | 2 | 8 | 4 | 2 Spalten | 2, Offset 1 |

Sie entsprechen der Property **Width** der Komponenten (`width-reduced`: Regular / Wide, `width-all`: Regular / Wide / Full).

### Layouts für Zitat und CV

| Platzhalter | Verwendung |
|---|---|
| `%srl-quote-wide-width` | Zitat ohne Bild, breit (8 Spalten, Offset 2) |
| `%srl-quote-with-image-image-regular-width` / `…-text-regular-width` | Zitat mit Porträt, normale Breite: Bildspalte (2) / Textspalte (4) |
| `%srl-quote-with-image-image-wide-width` / `…-text-wide-width` | Dasselbe für die breite Variante: Bild (2) / Text (6) |
| `%srl-cv-header-portrait` / `%srl-cv-header-content` | CV: Porträtspalte (2) / Inhaltsspalte (4) |

### Beispiel: eine neue Komponente mit den Standardbreiten

```scss
@use 'srl';

.srl-my-box {
  @extend %srl-grid-base;

  &__inner { @extend %srl-regular-width; }
  &.srl-wide &__inner { @extend %srl-wide-width; }
}
```

## Breakout-Grid (`breakout-grid.scss`)

Ein Grid mit benannten Linien, in dem einzelne Kinder aus der Inhaltsbreite bis zum Browserrand „ausbrechen“ können. Es wirkt ab `desktop` aufwärts.

| Platzhalter / Mixin | Verwendung |
|---|---|
| `%srl-breakout-grid-base` | Äußeres Grid mit den Linien `full-start` · `content-start` · `col` … · `content-end` · `full-end` |
| `%srl-breakout-grid-inner` | Kind als Subgrid zwischen `content-start` und `content-end` |
| `@include srl-breakout-grid-from-to($from, $to)` | Spannt ein Kind zwischen zwei Linien auf, Standard `full-start` / `full-end` |

Verwendet von den Startseiten-Komponenten (`hero-video`, `teaser`, `teaser-quote`).

Das Mixin gehört nicht zum Modul `srl`. Die Datei selbst laden (der Pfad ist relativ zur eigenen SCSS-Datei):

```scss
@use 'srl';
@use '../../../../src/assets/scss/placeholders/breakout-grid' as breakout;

.srl-my-hero {
  @extend %srl-breakout-grid-base;

  &__image { @include breakout.srl-breakout-grid-from-to(); }
}
```

## Buttons (`button.scss`)

Alle Buttons werden über CSS-Variablen gesteuert. Varianten ändern nur diese Variablen.

| Platzhalter | Verwendung |
|---|---|
| `%srl-button` | Basis-Button: Typografie button-text, Höhe `3.5em`, Pillenform, Rahmen, Zustände für Hover/Fokus/Aktiv, Icon-Größe |
| `%srl-button--primary` | Primärfarbe, weißer Text |
| `%srl-button--secondary` | Sekundärfarbe |
| `%srl-button--white` | Weißer Button (für dunkle Hintergründe) |
| `%srl-button--transparent-white` / `--transparent-black` | Transparent, weißer/schwarzer Text, Rahmen beim Hover |
| `%srl-button--ghost` | Sieht aus wie Text (kein Hintergrund, Rahmen oder Padding; erbt die Schrift) |
| `%srl-button--icon` | Runder Button nur mit Icon (49 × 49) |
| `%srl-button__switch` | Das Elternelement steuert den Button-Zustand (nutzt `srl.button-switch('.srl-button')`) |

```scss
.srl-my-cta {
  @extend %srl-button;
  @extend %srl-button--primary;
}
```

Einen einzelnen Button über die Variablen anpassen:

| Variable | Bedeutung |
|---|---|
| `--srl-button-color`, `--srl-button-bg-color`, `--srl-button-brd-color` | Standardzustand |
| `--srl-button-hover-*`, `--srl-button-focus-*`, `--srl-button-active-*` | Zustände (`-color`, `-bg-color`, `-brd-color`) |
| `--srl-button-height`, `--srl-button-padding-inline`, `--srl-button-gap`, `--srl-button-brd-size`, `--srl-button-brd-radius`, `--srl-button-image-size` | Größe und Form |

Aktiver Zustand: `.srl-active`, `[aria-expanded="true"]`, `[aria-selected="true"]` oder `[aria-current="page"]`.

## Zierlinie (`decoration-line.scss`)

| Platzhalter | Verwendung |
|---|---|
| `%srl-decoration-line` | Kurze graue Linie über dem Element (80px, im PDF 80pt × 1pt) mit oberem Padding |
| `%srl-decoration-line-reset` | Entfernt sie wieder |

Verwendet von der Link-Komponente.

## Icons (`fontawesome.scss`)

| Platzhalter | Verwendung |
|---|---|
| `%srl-icon-base` | Basis-Styles von Font Awesome (wie `fa.base()`) |
