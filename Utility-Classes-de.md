[English](Utility-Classes) · **Deutsch**

# Utility-Klassen

Diese Klassen werden aus den [[Design-Tokens|Design-Tokens-de]] erzeugt und stehen in jeder Ausgabe zur Verfügung: app, Editor, PDF, Word und XBRL. Sie in Vue-Templates, im Komponenten-HTML oder im Editor verwenden. Die Namen unten verwenden das Standardpräfix `srl-`.

## Farben

Für jede Farbe in `colors`:

| Klasse | Wirkung |
|---|---|
| `.srl-color-<name>` | `color: <name>` |
| `.srl-bg-<name>` | `background-color: <name>` (+ `color: on-<name>`, wenn diese Farbe existiert) |
| `.srl-bg-transparent` | `background-color: transparent` |

Für `on-*`-Farben wird keine `bg`-Klasse erzeugt.

```html
<section class="srl-bg-primary-1000">Text automatically uses on-primary-1000</section>
<span class="srl-color-secondary-1000">Highlighted</span>
```

## Typografie

Für jeden Textstil in `typography`:

| Klasse | Wirkung |
|---|---|
| `.srl-typo-<name>` | Schriftfamilie, Größe, Zeilenhöhe, Gewicht, Stil (+ Farbe, Laufweite, Text-Transform, falls definiert), responsive |

```html
<p class="srl-typo-lead">…</p>
```

Die Klasse setzt keine Abstände. Werden sie gebraucht, das Mixin mit `true` verwenden: `@include srl.typography-lead(true)`.

## Abstände

Für jede Stufe `<n>` in `spacer.spacer` (z. B. `100`, `200`, `400`):

| Margin | Padding | Eigenschaft |
|---|---|---|
| `.srl-ma-<n>` | `.srl-pa-<n>` | alle Seiten |
| `.srl-my-<n>` | `.srl-py-<n>` | oben + unten (`block`) |
| `.srl-mx-<n>` | `.srl-px-<n>` | links + rechts (`inline`) |
| `.srl-mt-<n>` | `.srl-pt-<n>` | oben |
| `.srl-mr-<n>` | `.srl-pr-<n>` | rechts |
| `.srl-mb-<n>` | `.srl-pb-<n>` | unten |
| `.srl-ml-<n>` | `.srl-pl-<n>` | links |

Gaps (Flex/Grid): `.srl-gap-<n>`, `.srl-row-gap-<n>`, `.srl-column-gap-<n>`.

Jede Klasse gibt es auch mit `-none` (Wert `0`), z. B. `.srl-mt-none`, `.srl-gap-none`.

Die Werte folgen den Breakpoints und Druckwerten des Spacers. In Word werden physische Eigenschaften verwendet (`margin-top`), sonst logische (`margin-block-start`).

```html
<div class="srl-mt-400 srl-px-200">…</div>
```

## Hilfsklassen

| Klasse | Wirkung |
|---|---|
| `.srl-italic` | `font-style: italic` |
| `.srl-list-reset` | Entfernt Listenstil, Margin und Padding (auch bei `li`) |
| `.srl-trim-margins` | Erstes Kind ohne oberen Abstand, letztes Kind ohne unteren Abstand |
| `.srl-clearfix` | Hebt Floats auf |

## Komponenten-Properties

Die Klassen, die die Livingdocs-Properties setzen (z. B. `srl-horizontal-center`, `srl-reverse`, `srl-hide-quote-characters`), stehen in den [[Komponenten-Properties|Component-Properties-de]].

## CSS Custom Properties

Alle Tokens gibt es auch als CSS-Variablen auf `:root`, z. B. für Inline-Styles oder einfaches CSS:

| Variable | Quelle |
|---|---|
| `--srl-color-<name>` | colors |
| `--srl-typo-<name>-<property>` | typography |
| `--srl-spacer-<n>` | spacer |
| `--srl-container-max-width`, `--srl-container-padding` | grid.containers |
| `--srl-gutter-columns`, `--srl-gutter-column-gap`, `--srl-gutter-row-gap` | grid |
| `--srl-breakpoint-<name>` | grid.breakpoints |

Eigene responsive Variablen lassen sich mit `srl.system-add-root-style()` registrieren. Siehe [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de]].
