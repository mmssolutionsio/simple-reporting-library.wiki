[English](SCSS-Mixins-and-Functions) · **Deutsch**

# SCSS-Mixins und -Funktionen

Alles ist über ein Modul verfügbar:

```scss
@use 'srl';
```

Jedes Modul wird mit einem Präfix weitergereicht: `srl.system-*`, `srl.grid-*`, `srl.colors-*`, `srl.typography-*`, `srl.spacer-*`, `srl.helpers-*`, `srl.editor-*`, `srl.fonts-*`, `srl.button-*`. `meta` wird ohne Präfix weitergereicht. Die `%placeholders` aus `src/assets/scss/placeholders/` werden ebenfalls über `srl` geladen, Mixins, Funktionen und Variablen in diesen Dateien sind aber **nicht** als `srl.…` verfügbar (siehe [[SCSS-Platzhalter|SCSS-Placeholders-de]]).

Font Awesome ist ein eigenes Modul: `@use 'srl/fa';`.

---

## system

| API | Beschreibung |
|---|---|
| `srl.$system-build` | Aktuelles Target: `app`, `editor`, `pdf`, `word`, `xbrl` |
| `srl.$system-environment` | `development` oder `production` |
| `srl.system-size-unit($px, $unit: false)` | Rechnet einen px-Wert ohne Einheit in die Build-Einheit um (`rem`, in Word `pt`). Werte mit Einheit bleiben unverändert; `false`/`null` werden zu `unset`. Optionale Ziel-Einheit: `rem`, `pt`, `px`, `in`, `cm`, `mm`, `pc`, `Q`, `em`. |
| `srl.system-add-root-style($name, $value, $breakpoint: false, $behavior: false)` | Registriert eine CSS-Variable `--$name` auf `:root`. Mit `$breakpoint` gilt der Wert nur in diesem Breakpoint. Mit `$behavior` `up` oder `down` gilt er ab oder bis zu diesem Breakpoint. |
| `srl.system-root-style($name, $default: unset)` | Liest eine Variable: `var(--$name, $default)`. In Word-Builds gibt sie den aufgelösten Wert zurück. |
| `srl.system-strip-unit($n)`, `srl.system-round-if-unit($n)`, `srl.system-map-get-next($map, $key)` | Kleine Hilfsfunktionen |

```scss
// Responsive eigene Variable
@include srl.system-add-root-style(srl-header-height, srl.system-size-unit(64));
@include srl.system-add-root-style(srl-header-height, srl.system-size-unit(96), desktop, up);

.srl-header { height: srl.system-root-style(srl-header-height); }

// Target-spezifische Styles
@if srl.$system-build == 'pdf' { … }
```

Für Werte, die sich pro Breakpoint ändern, `system-add-root-style` statt fest codierter Media Queries verwenden. So funktioniert die Word-Ausgabe weiter, weil Word den aufgelösten Wert bekommt.

Word kennt keine CSS Custom Properties. In Code, der auch für Word kompiliert wird (z. B. `general.scss`), nie `var(--srl-…)` von Hand schreiben; `srl.system-root-style()` oder die Token-Funktionen verwenden.

`srl.system-size-unit()` rechnet nur Zahlen ohne Einheit um, die nicht `0` sind. Ein Wert, der schon eine Einheit hat, wird unverändert zurückgegeben: `12pt` direkt schreiben statt `srl.system-size-unit(12pt)`.

## grid

### Media Queries

| Mixin | Media Query |
|---|---|
| `srl.grid-media-up($bp)` | ab `$bp` aufwärts (keine Query für den Basis-Breakpoint) |
| `srl.grid-media-down($bp)` | bis zum Ende von `$bp` |
| `srl.grid-media($bp)` | nur innerhalb von `$bp`; `print` → `@media print` |
| `srl.grid-media-between($from, $to)` | vom Anfang von `$from` bis zum Ende von `$to` |

```scss
.my-teaser {
  flex-direction: column;
  @include srl.grid-media-up(tablet-ls) { flex-direction: row; }
}
```

### Layout

| Mixin / Funktion | Beschreibung |
|---|---|
| `srl.grid-container()` | `max-width` + Inline-Padding aus `grid.containers` |
| `srl.grid-container-fluid()` | Nur Inline-Padding |
| `srl.grid-row()` | CSS-Grid mit Spaltenanzahl und Abständen des aktuellen Breakpoints |
| `srl.grid-col($span, $bp: false, $bp-end: false)` | Erstreckt sich über `$span` Spalten. Mit `$bp` **nur innerhalb des Bereichs von `$bp`**; mit `$bp` und `$bp-end` vom Anfang von `$bp` bis zum Ende von `$bp-end` |
| `srl.grid-offset($offset, $bp: false)` | Beginnt das Element nach `$offset` Spalten. Mit `$bp` **nur innerhalb des Bereichs von `$bp`** |
| `srl.grid-pdf-flex-col($span)` | Breite von `$span` Druckspalten (das PDF verwendet Flex statt CSS-Grid) |
| `srl.grid-calculate-pdf-col-span-minus-one-gutter($span)`, `…-plus-one-gutter($span)`, `srl.grid-calculate-pdf-col-start($col)` | Breiten- und Positionsberechnungen für das PDF |
| `srl.grid-get-container-max-width()`, `srl.grid-get-container-padding()`, `srl.grid-get-gutter-columns()`, `srl.grid-get-gutter-column-gap()`, `srl.grid-get-gutter-row-gap()` | Aktuelle Grid-Werte als `var(…)` |
| `srl.grid-get-breakpoint($bp)` | `var(--srl-breakpoint-<bp>)`; schlägt bei einem unbekannten Breakpoint fehl. Vor 1.0.55 gab sie eine Variable mit doppeltem Bindestrich zurück, die nicht existiert |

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

> **`grid-col($span, $bp)` heißt nicht „ab `$bp` aufwärts“.** Es verwendet `grid-media($bp)`, das ein Pixel vor dem nächsten Breakpoint endet. `srl.grid-col(8, desktop)` gilt deshalb nicht auf `desktop-large`. Für „ab diesem Breakpoint“ den Aufruf wie oben in `srl.grid-media-up($bp)` einschließen. Dasselbe gilt für `grid-offset`.

Für die üblichen Komponentenbreiten stattdessen die fertigen Platzhalter verwenden (`%srl-regular-width`, `%srl-wide-width` …). Sie berücksichtigen PDF, Word und XBRL bereits.

## colors

| API | Beschreibung |
|---|---|
| `srl.colors-<name>()` | Für jede Farbe erzeugt, z. B. `srl.colors-primary-1000()` |
| `srl.colors-get($name)` | Dasselbe mit dem Namen als Argument (schlägt fehl, wenn die Farbe nicht existiert) |

## typography

| API | Beschreibung |
|---|---|
| `@include srl.typography-<name>($margins: false)` | Für jeden Textstil erzeugt. Setzt alle Schrifteigenschaften; mit `true` auch `margin-top`/`-bottom` |
| `@include srl.typography-get($name, $margins: false)` | Dasselbe mit dem Namen als Argument |
| `srl.typography-get-font-size($name)`, `-get-line-height`, `-get-font-family`, `-get-font-weight`, `-get-font-style`, `-get-font-color`, `-get-letter-spacing`, `-get-text-transform`, `-get-margin-top`, `-get-margin-bottom` | Einzelne Werte |
| `@include srl.typography-set-font-size($name, $value)` (und `set-…` für jede Eigenschaft) | Überschreibt eine Eigenschaft des Textstils lokal (setzt die CSS-Variable) |

```scss
.srl-quote {
  @include srl.typography-quote();

  &--small { @include srl.typography-set-font-size(quote, 18); }
}
```

- Das **Mixin** für einen kompletten Textstil verwenden, die **Getter**, wenn nur einzelne Werte gebraucht werden, z. B. Tabellenzellen, die die Größe aus einem Stil und das Gewicht aus einem anderen nehmen, oder eine Liste, die auf dem Zeilenraster des Fließtexts liegt: `line-height: srl.typography-get-line-height('paragraph');`.
- Das Mixin und die meisten Getter schlagen bei einem unbekannten Namen mit einem Sass-`@error` fehl. `get-font-weight`, `get-letter-spacing` und `get-text-transform` prüfen den Namen **nicht** und geben stillschweigend `var(--…, unset)` zurück. Namen, die an sie übergeben werden, doppelt prüfen.
- Gibt es ein Aussehen als eigenen Textstil, diesen Eintrag in `srl.config.json` ändern, statt ihn im Komponenten-SCSS zu überschreiben (siehe [[Best Practices|Best-Practices-de]]).

## spacer

| API | Beschreibung |
|---|---|
| `srl.spacer-get($n)` | Abstandswert `$n` als `var(--srl-spacer-$n)` |
| `srl.spacer-margin($n)`, `-margin-block`, `-margin-inline`, `-margin-top`, `-margin-right`, `-margin-bottom`, `-margin-left` | Margin-Mixins |
| `srl.spacer-padding($n)`, `-padding-block`, `-padding-inline`, `-padding-top`, `-padding-right`, `-padding-bottom`, `-padding-left` | Padding-Mixins |
| `srl.spacer-gap($n)`, `-row-gap`, `-column-gap` | Gap-Mixins |
| `srl.spacer-component-margin($group-or-map)` | Abstand zwischen benachbarten Komponenten, siehe [[Design-Tokens|Design-Tokens-de#spacermarginsgroup--abstände-zwischen-komponenten]] |

Außerhalb von Word schreiben die Margin- und Padding-Mixins logische Eigenschaften (`margin-block-start` …). In Word schreiben sie physische.

## helpers

| Mixin | Beschreibung |
|---|---|
| `srl.helpers-trim-margins` | Kein oberer Abstand beim ersten Kind, kein unterer Abstand beim letzten Kind |
| `srl.helpers-list-reset()` | Entfernt das Listen-Styling |
| `srl.helpers-list-default($style: circle)` | Standard-Listen-Styling |
| `srl.helpers-clearfix` | Hebt Floats auf |
| `srl.helpers-editor-label($text)` | Label in der linken oberen Ecke einer Komponente im Livingdocs-Editor |
| `srl.helpers-editor-label-with-icon($text, $icon: grip-dots-vertical)` | Editor-Label mit einem Font-Awesome-Icon |
| `srl.helpers-editor-label-icon($icon: grip-dots-vertical)` | Rundes Icon-Label, das beim Hover erscheint |

Die Editor-Labels in `scss/editor.scss` einer Komponente verwenden, z. B. für Container, die im Editor leer aussehen:

```scss
.srl-pdf-pagebreak { @include srl.helpers-editor-label('PDF page break'); }
```

## editor

Gemeinsame Styles für den Livingdocs-Editor (seit 1.0.56). Der `ldd`-Build bindet sie automatisch ein, nach der `general.scss` des Projekts und vor dessen `ldd.scss`, `editor.scss` und den Komponenten-Styles. Sie sind nicht Teil von app, PDF, Word oder XBRL. `srl` allein zu importieren erzeugt keine Editor-Regeln.

Sie umfassen Komponenten-Hervorhebungen, Platzhalter (`.srl-placeholder`, `.srl-placeholder__text`), Inline-Marker für Kennzahlen (`span.srl-key-figure`), Facts (`span.srl-fact`), Nowrap und temporäre Hervorhebungen, Überschriften-Labels und die Hilfskomponenten. Sie verwenden die Projekt-Tokens, wo es sie gibt, und sonst eingebaute Ersatzwerte, z. B. für Spacer `1600` oder die Textstile `editor-label-text` und `editor-heading-label-text`.

| API | Beschreibung |
|---|---|
| `srl.editor-color($role)` | Editor-Farbe als `var(--srl-color-<token>, <fallback>)`. Rollen: `highlight` (`shade-200`), `background` (`primary-1000`), `emphasis` (`primary-1000`), `text` (`white-1000`) |
| `srl.editor-spacer($token, $fallback)` | `var(--srl-spacer-<token>, $fallback)` |
| `@include srl.editor-inline-marker($accent, $background, $icon: null)` | Farbiger Inline-Marker mit Padding und optionalem Font-Awesome-Icon |
| `@include srl.editor-placeholders`, `-key-figure`, `-fact`, `-nowrap`, `-highlight`, `-temp-highlight`, `-headings`, `-component-highlight`, `-components` | Die einzelnen Teile; `srl.editor-core-styles` bindet sie alle ein |

Platzhalter nehmen die volle Breite ein und haben ihr eigenes vertikales Padding (Spacer `200`) und ihren eigenen Außenabstand (Spacer `1600`).

Projektspezifische Editor-Styles in `src/assets/scss/editor.scss` ablegen. Die Datei wird nach den gemeinsamen Styles geladen und überschreibt sie bei gleicher Spezifität. Beim Aktualisieren eines älteren Projekts die Regeln aus dessen `editor.scss` entfernen, die jetzt die gemeinsamen Styles liefern (Platzhalter, Marker für Kennzahlen, Facts und Nowrap); gewollte Änderungen und das `@use 'web';` behalten. Spätere Änderungen der gemeinsamen Styles kommen erst nach einem neuen Build und Deployment des Designs an.

## meta

| Funktion | Beschreibung |
|---|---|
| `srl.$meta` | Die komplette `meta`-Map aus `srl.config.json` |
| `srl.get($path)` | Wert an einem Pfad, z. B. `srl.get((table, border, regular, width))`. Gibt `false` zurück, wenn er fehlt |
| `srl.is($path)` | `true`, wenn der Pfad existiert |

```scss
@use 'sass:map';
$border: map.get(srl.$meta, table, border, regular);
```

## button

| Mixin | Beschreibung |
|---|---|
| `srl.button-switch($selector)` | Wendet die Hover-, Focus- und Active-Farben eines Buttons auf `$selector` an, wenn das *Elternelement* gehovert, fokussiert oder aktiv ist (z. B. steuert eine ganze Teaser-Karte ihren Button) |

## Font Awesome (`@use 'srl/fa'`)

Free oder Pro wird automatisch über die Vite-Aliase `fa-source` / `fa-font` gewählt.

| Mixin | Beschreibung |
|---|---|
| `fa.base()` | Basis-Styles für Icons (Schriftfamilie, Glättung, Zeilenhöhe …) |
| `fa.icon($name)` | Icon als `::before` im Standardstil |
| `fa.solid($name)`, `fa.regular($name)`, `fa.light($name)`, `fa.thin($name)`, `fa.brands($name)` | Icon als `::before` in einem bestimmten Stil (light/thin brauchen Pro) |
| `fa.content($name, $style: solid)` | Setzt nur `content` (für eigene `::before`/`::after`) |
| `fa.size($size)` | Icon-Größe |

```scss
@use 'srl/fa';

.srl-download-link {
  @include fa.base();
  @include fa.solid(download);
}
```
