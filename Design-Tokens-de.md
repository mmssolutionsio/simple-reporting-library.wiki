[English](Design-Tokens) · **Deutsch**

# Design-Tokens

Alle Designentscheidungen eines Projekts stehen in **`srl.config.json`** im Projekt-Root. Farben, Schriftgrößen oder Breakpoints werden nie von Hand geschrieben – sie werden einmal als Tokens definiert und überall verwendet.

## Was mit den Tokens passiert

![Pipeline der Design-Tokens](images/token-pipeline.svg)


```
srl.config.json
      │  srl beaver (läuft automatisch in `npm run dev` und beim Build)
      ▼
srl/config.scss        → Tokens als Sass-Maps
srl/colors.scss        → eine Funktion pro Farbe      colors-primary-1000()
srl/typography.scss    → ein Mixin pro Textstil       typography-paragraph()
      │
      ▼  jede Ausgabe (app, ldd, pdf, word, xbrl) bindet init-root + core-styles ein
:root { --srl-… }      → CSS Custom Properties (pro Breakpoint)
.srl-…                 → Utility-Klassen (siehe Utility-Klassen)
```

Im eigenen SCSS reicht:

```scss
@use 'srl';

.my-box {
  @include srl.typography-paragraph();
  color: srl.colors-primary-1000();
  @include srl.spacer-margin-top(400);
}
```

> Nach einer Änderung an `srl.config.json` erzeugt der Dev-Server alles automatisch neu. `npx srl beaver` nur außerhalb des Dev-Servers von Hand ausführen.

## Allgemeine Regeln

- Nur diese Schlüssel der obersten Ebene werden gelesen: `system`, `fonts`, `meta`, `grid`, `colors`, `typography`, `spacer`, `helpers`.
- Listen von Objekten mit `name` (colors, typography) werden zu Maps mit diesem Namen als Schlüssel. Die Reihenfolge spielt keine Rolle, aber **doppelte Namen überschreiben sich stillschweigend**: Der letzte gewinnt.
- Strings, die außerhalb von Klammern einen `.` oder ein `,` enthalten und keine Größe sind, werden automatisch in Anführungszeichen gesetzt (Font-Stacks).
- Die ganze Datei wird außerdem ins App-Bundle eingebettet und ist zur Laufzeit über `useSrlConfig()` verfügbar.

### Einheiten

| Wert | Ergebnis |
|---|---|
| Zahl ohne Einheit, z. B. `16` | Design-px (96 dpi, Root-Größe 16), umgerechnet in die Ziel-Einheit: `rem` für app, Editor, pdf und xbrl, `pt` für Word |
| String mit Einheit, z. B. `"9pt"` | Bleibt, wie er ist. `pt` für reine Druckwerte verwenden |
| `0` | `0` |
| `false` / `null` | `unset` |

---

## `colors`

```json
"colors": {
  "colors": [
    { "name": "primary-1000", "color": "#F05000" },
    { "name": "on-primary-1000", "color": "#ffffff" },
    { "name": "shade", "color": "#6C757D" }
  ]
}
```

| Erzeugt | Beispiel |
|---|---|
| CSS-Variable | `--srl-color-primary-1000: #F05000` |
| SCSS-Funktion | `srl.colors-primary-1000()` → `var(--srl-color-primary-1000)` |
| Utility-Klassen | `.srl-color-primary-1000`, `.srl-bg-primary-1000` |

Konventionen:
- **`on-<name>`** ist die Textfarbe auf `<name>`. `.srl-bg-primary-1000` setzt dann auch `color` auf `on-primary-1000`.
- **`shade`**: Gibt es eine Farbe mit dem Namen `shade`, werden daraus automatisch die Farben `shade-50` … `shade-950` erzeugt, sofern sie nicht selbst definiert sind.

## `typography`

Jeder Eintrag ist ein Textstil:

```json
{
  "name": "paragraph",
  "font-family": "Inter",
  "font-size": 16,
  "line-height": 1.5,
  "font-weight": 400,
  "letter-spacing": 0,
  "text-transform": "none",
  "color": "black-1000",
  "margin-top": 0,
  "margin-bottom": 0,
  "media": {
    "print": { "font-size": "9pt" },
    "up":    { "desktop": { "font-size": 18 } },
    "down":  { "phone-ls": { "font-size": 15 } }
  }
}
```

- `line-height` ist ein Faktor ohne Einheit und wird zu `em` (12pt auf 9pt-Text: `1.333333`).
- `color` verweist auf einen Farbnamen aus `colors`.
- `media` kann diese Schlüssel enthalten:
  - `print` oder ein einzelner Breakpoint-Name: gilt nur in diesem Bereich. `print` landet in `@media print { :root { … } }`, das PDFreactor und der Word-Build verwenden.
  - `up.<breakpoint>`: gilt ab diesem Breakpoint aufwärts
  - `down.<breakpoint>`: gilt bis zu diesem Breakpoint
- Innerhalb von `media` nur `font-family`, `font-size`, `line-height`, `font-style`, `font-weight`, `margin-top` und `margin-bottom` überschreiben. **`color`, `letter-spacing` und `text-transform` in einem Media-Block machen den Sass-Build kaputt.**
- Das Aussehen eines Textstils hier ändern, nicht im Komponenten-SCSS. Einen einzelnen Wert in einer Komponente zu überschreiben ist für echte Sonderfälle in Ordnung, am besten mit einem Getter aus einem anderen Stil (siehe [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de#typography]]).

| Erzeugt | Beispiel |
|---|---|
| CSS-Variablen | `--srl-typo-paragraph-font-size`, `-line-height`, `-font-family`, `-font-weight`, `-font-style`, `-letter-spacing`, `-text-transform`, `-font-color`, `-margin-top`, `-margin-bottom` |
| SCSS-Mixin | `@include srl.typography-paragraph();` oder mit Abständen `srl.typography-paragraph(true)` |
| Utility-Klasse | `.srl-typo-paragraph` |

Weil die Werte CSS-Variablen sind, lässt sich ein Textstil lokal überschreiben:

```scss
.my-teaser { --srl-typo-paragraph-font-size: 1.25rem; }
```

Word kennt keine CSS-Variablen, deshalb wirken solche Überschreibungen dort nicht (ebenso `srl.typography-set-…`, das dieselbe Variable schreibt). Für Word die Eigenschaft selbst in `word.scss` setzen, z. B. `font-size: 10pt;`.

## `spacer`

### `spacer.spacer` – die Abstandsskala

```json
"spacer": {
  "100": { "size": 8,  "media": { "print": { "size": "4pt" } } },
  "400": { "size": 32, "media": { "print": { "size": "16pt" }, "up": { "desktop": { "size": 40 } } } }
}
```

| Erzeugt | Beispiel |
|---|---|
| CSS-Variable | `--srl-spacer-400` |
| SCSS | `srl.spacer-get(400)`, `@include srl.spacer-margin-top(400)` … |
| Utility-Klassen | `.srl-mt-400`, `.srl-pa-100`, `.srl-gap-200` … |

Ist kein `print`-Wert gesetzt, gilt der Bildschirmwert auch für den Druck.

### `spacer.margins.group` – Abstände zwischen Komponenten

Margin-Gruppen legen den vertikalen Abstand **zwischen benachbarten Komponenten** fest:

```json
"margins": {
  "group": {
    "text": {
      "all": 200,
      "title-h2": 800,
      "image": 800
    }
  }
}
```

Das bedeutet: *Nach einem Element mit der Klasse `.srl-margin-group-text` bekommt das nächste Element `margin-top: spacer 200`. Ist das nächste Element ein `.srl-title-h2` oder `.srl-image`, bekommt es stattdessen `spacer 800`.*

![Margin-Gruppen](images/margin-groups.svg)


- `all` steht für jedes folgende Element (`*`).
- Einfache Namen werden zu `.srl-<name>`. Werte, die mit `.`, `#`, `[`, `:` oder `*` beginnen, werden unverändert als Selektoren verwendet.
- Schlüssel müssen auf vorhandene Komponentenklassen verweisen. Einträge für entfernte Komponenten bleiben als tote Regeln stehen; sie zusammen mit der Komponente entfernen.

Um eine Gruppe anzuwenden, der Komponente die Klasse geben und das Mixin in ihr SCSS einbinden:

```html
<p class="srl-paragraph srl-margin-group-text">…</p>
```

```scss
@include srl.spacer-component-margin(text);
```

Das Mixin berücksichtigt auch verschachtelte Container, den Aside-Container, XBRL-Wrapper-Elemente und die PDF-Split-Elemente (`-first` / `-last`).

Für einmalige Regeln lässt sich statt eines Gruppennamens eine Map übergeben:

```scss
$margins: (
  ('.srl-lead', '*'): 1600,
  ('.srl-lead', '.srl-button-container--search'): 400,
);
@include srl.spacer-component-margin($margins);
```

## `grid`

```json
"grid": {
  "breakpoints": { "print": 0, "phone-pt": 0, "phone-ls": 576, "tablet-pt": 768, "tablet-ls": 992, "desktop": 1200, "desktop-large": 1400 },
  "containers":  { "phone-pt": { "padding": 16 }, "desktop": { "padding": 32, "max-width": 1354 } },
  "columns":     { "print": 8, "phone-pt": 4, "tablet-pt": 8, "desktop": 12 },
  "gutter":      { "print": { "column-gap": "16pt" }, "phone-pt": { "column-gap": 16 }, "desktop": { "column-gap": 32 } }
}
```

- `breakpoints` sind Mindestbreiten in px. Der Breakpoint mit `0` (neben `print`) ist die Basis und steht in keiner Media Query. `print` wird zu `@media print`.
- XBRL verliert im Build alle `@media`-Blöcke und verwendet deshalb immer die Basiswerte von Grid, Typografie und Spacer (siehe [[Build|Build-de#xbrl]]).
- Für `gutter` entweder `gap` für beide Richtungen verwenden oder `row-gap` / `column-gap` einzeln.

| Erzeugt | Ändert sich pro Breakpoint |
|---|---|
| `--srl-container-max-width`, `--srl-container-padding` | ✔ |
| `--srl-gutter-columns`, `--srl-gutter-column-gap`, `--srl-gutter-row-gap` | ✔ |
| `--srl-breakpoint-<name>` | |
| Mixins `srl.grid-media-up(desktop)` … | siehe [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de]] |

## `meta`

Frei gestaltbare Einstellungen für Komponenten, etwa Tabellen-Paddings, Breiten von Listenmarkern, Anführungszeichen oder PDF-Ränder. Daraus wird kein CSS erzeugt. Komponenten lesen sie im SCSS:

```scss
@use 'sass:map';
@use 'srl';

$quote-open: map.get(srl.$meta, quote, quote-open);

// oder mit den Hilfsfunktionen
@if srl.is((pdf, margin)) {
  margin-top: srl.get((pdf, margin, top));
}
```

Projektspezifische Komponenteneinstellungen hier ablegen, statt sie im Komponenten-SCSS fest zu codieren.

- `meta`-Werte werden **nicht umgerechnet**. Größen in `srl.system-size-unit(…)` einschließen: `srl.system-size-unit(map.get(srl.$meta, pdf, margin, top))`.
- Konvention für druckspezifische Werte: ein Schlüssel mit dem Suffix `-pdf` neben dem Bildschirm-Schlüssel, z. B. `number-width` / `number-width-pdf`.

## `fonts` (optional)

```json
"fonts": {
  "font-base-path": "src/assets/fonts",
  "fonts": ["Inter"]
}
```

Jeder Eintrag ist ein Ordner unterhalb von `font-base-path`, der eine `styles.json` enthält. Daraus werden `@font-face`-Regeln erzeugt.

## Build-Variablen

Jeder Build ergänzt `system.build` (`app`, `editor`, `pdf`, `word`, `xbrl`) und `system.environment`. Damit lässt sich ausgabespezifisches SCSS schreiben:

```scss
@if srl.$system-build == 'pdf' {
  break-inside: avoid;
}
```

Weil Word keine CSS-Variablen unterstützt, geben `srl.system-root-style()` und alle Token-Funktionen in Word-Builds den **aufgelösten Wert** zurück (zuerst die Druckwerte) statt `var(--…)`.
