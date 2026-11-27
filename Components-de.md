[English](Components) · **Deutsch**

# Komponenten

Diese Seite erklärt, wie eine Komponente aufgebaut ist. Die Komponenten, die mit dem Paket ausgeliefert werden, stehen in [[Komponentenbibliothek|Component-Library-de]].

Livingdocs-Komponenten liegen im Projekt unter `livingdocs/`:

```
livingdocs/
└── <NNN.Group>/
    └── <NNN.component-name>/
        ├── ld-conf.json        # name, label, properties, directives, allowedParents …
        ├── <name>.html         # Markup der Livingdocs-Komponente (genau eine .html)
        ├── <name>.vue          # optional – Vue-Komponente, global als <srl-ld-name>
        ├── <name>/             # optional – Unterkomponenten, die die .vue-Datei nutzt
        ├── properties.json     # optional – Properties der Komponente (.json/.js/.ts)
        └── scss/
            ├── general.scss    # app, ldd, pdf, word – nicht xbrl
            ├── web.scss        # app + Editor, nur über @use "web"
            ├── app.scss
            ├── editor.scss     # Livingdocs-Editor (ldd), Alias ldd.scss
            ├── pdf.scss
            ├── word.scss
            └── xbrl.scss       # muss selbst @use 'general' enthalten
```

## Namen und Reihenfolge

- Zahlenpräfixe (`010.`, `020.` …) legen nur die Reihenfolge im Editor und im zusammengeführten SCSS fest. Sie werden aus den Namen entfernt. Die Präfixe mit führenden Nullen schreiben, weil die Ordner alphabetisch sortiert werden. Umnummerieren ist gefahrlos: Nur die Reihenfolge ändert sich.
- **Der Ordnername ohne Präfix muss gleich `name` in `ld-conf.json` sein.** Sonst wird die Komponente nicht in ihrer Gruppe aufgeführt und der Design-Validator schlägt fehl. Ordnername, `name` in `ld-conf.json`, Dateiname `<name>.html` und die BEM-Blockklasse `srl-<name>` identisch halten.
- Ein Ordner gilt nur als Komponente, wenn er eine `.html`-Datei und eine `ld-conf.json` enthält.
- Jeder Gruppenordner wird zu einer Gruppe, auch ohne Komponenten. Das Gruppenlabel ist der Ordnername ohne Präfix; das erste `_and_` wird zu ` / `, jedes andere `_` zu einem Leerzeichen (`140.Key_Figures` → „Key Figures“, `150.Very_Long_Name` → „Very Long Name“). Vor Version 1.0.55 wurde nur das erste `_` ersetzt. Labels müssen eindeutig sein.
- `999.Properties/` enthält gemeinsame Properties, die Komponenten in `ld-conf.json` über ihren Namen referenzieren. Der Ordner wird immer nach allen Komponenten importiert.
- **Nur Ordner direkt in `livingdocs/`.** Der Gruppen-Mapper löscht einfache Dateien auf dieser Ebene.

## Templates

- BEM mit dem Präfix `srl-`: Block `srl-<name>`, Elemente `srl-<name>__<part>`. Grid-Komponenten verwenden `srl-grid` am Root und `srl-grid__inner` darin.
- Livingdocs-Direktiven (`doc-editable`, `doc-container`, `doc-image`, `doc-link`, `doc-include` …): Die Namen müssen pro Komponente eindeutig sein, `doc-link` darf nur einmal vorkommen, und jede in `ld-conf.json` konfigurierte Direktive muss im HTML vorhanden sein.
- **Whitespace zwischen Tags wird entfernt**, wenn das Design gebaut wird. Sich nicht auf Leerzeichen zwischen Inline-Elementen verlassen; sie in den Text setzen oder `&nbsp;` verwenden.
- Klassen, die der Editor umschalten soll, gehören in die [[Komponenten-Properties|Component-Properties-de]], nicht ins Template.

## SCSS pro Target

Der Build sammelt das Komponenten-SCSS pro Target in `.srl/imports/<target>.scss`:

| Komponentendatei | app | ldd (Editor) | pdf | word | xbrl |
|---|---|---|---|---|---|
| `general.scss` | ✓ | ✓ | ✓ | ✓ | – |
| `app.scss` | ✓ | | | | |
| `editor.scss` / `ldd.scss` | | ✓ | | | |
| `pdf.scss` | | | ✓ | | |
| `word.scss` | | | | ✓ | |
| `xbrl.scss` | | | | | ✓ |
| `web.scss` | über `@use "web"` | über `@use "web"` | | | |

- Styles für Web und Editor gehören in `web.scss`; `app.scss` und `editor.scss` binden sie mit `@use "web";` ein.
- Styles, die auch in XBRL erscheinen sollen, brauchen `@use 'general';` in `xbrl.scss`. XBRL verliert im Build alle `@media`-Blöcke (siehe [[Build|Build-de#xbrl]]).
- Reine Editor-Hilfen (Labels, Rahmen, `srl.helpers-editor-label(…)`) gehören in `editor.scss`. Platzhalter, Inline-Marker (Kennzahlen, Facts, Nowrap) und Überschriften-Labels kommen aus den gemeinsamen Editor-Styles des Pakets; sie nicht ins Projekt kopieren.
- Braucht eine `general.scss` Target-spezifische Regeln, mit `@if srl.$system-build == 'pdf' { … }` verzweigen.

Reihenfolge innerhalb einer Target-Datei: srl-Konfiguration und Root-Variablen → Fonts → `src/assets/scss/general.scss` (nicht xbrl) → die gemeinsamen Editor-Styles (nur `ldd`, siehe [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de#editor]]) → die globale Target-Datei → pro Komponente (alphabetisch) `general.scss`, dann die Target-Datei → Properties → Core Styles.

## Vue-Komponenten

Interaktives Verhalten einer Komponente wird als **Vue-Komponente im Komponentenordner** umgesetzt. Beispiel `040.Media/010.table/`:

```
010.table/
├── ld-conf.json
├── table.html
├── table.vue          # → globale Komponente SrlLdTable / <srl-ld-table>
└── table/
    ├── responsive.vue # Unterkomponenten, von table.vue importiert
    └── download.vue
```

- Jede `.vue`-Datei direkt im Komponentenordner wird als **globale** Async-Komponente mit dem Namen `SrlLd<Name>` registriert. Sie ist überall ohne Import nutzbar, im Komponenten-HTML als `<srl-ld-<name>>`. Die Registrierung wird automatisch generiert (`.srl/plugins/asyncLdComponent.ts`).
- `.vue`-Dateien in Unterordnern werden nicht registriert. Sie in der Hauptkomponente importieren.

Im Komponenten-HTML das editierbare Livingdocs-Markup mit dem Custom Element umschließen. Die Vue-Komponente rendert es über ihren `<slot />`:

```html
<div class="srl-table srl-margin-group-table">
  <srl-ld-table
    data-replace-tag="div"
    data-remove-from-xhtml="transient"
    data-remove-from-pdf="transient"
  >
    <div class="srl-table__container" doc-include="nswow-table">…</div>
  </srl-ld-table>
</div>
```

```vue
<script setup lang="ts">
const props = withDefaults(defineProps<{ responsive?: boolean; download?: boolean }>(), {
  responsive: true,
  download: false,
});
</script>

<template>
  <div>
    <TableResponsive v-if="props.responsive" />
    <slot />
    <TableDownload v-if="props.download" />
  </div>
</template>
```

> **Wichtig: `data-replace-tag` immer am Custom Element setzen.**
> Jedes Vue-Custom-Element (`<srl-ld-…>`) **muss** ein Attribut `data-replace-tag` haben (z. B. `data-replace-tag="div"`), **außer** das Element wird mit `data-remove-from-xhtml` aus der XHTML-Ausgabe entfernt. Sonst bleibt das unbekannte Custom Element in der XHTML/XBRL-Ausgabe und macht sie inkonsistent.
>
> | Custom Element hat … | OK? |
> |---|---|
> | `data-replace-tag="div"` | ✅ |
> | `data-remove-from-xhtml="complete"` oder `"transient"` | ✅ |
> | ein Elternelement hat `data-remove-from-xhtml="complete"` (z. B. der Root der Video-Komponente) | ✅ |
> | keins davon | ❌ macht das XHTML kaputt |

Alle Export-Attribute stehen unter [[Komponentenbibliothek|Component-Library-de#ausgabespezifisches-markup]]. Wie die App das exportierte HTML in Vue umwandelt, beschreibt [[Rendering in der Web-App|Web-App-Rendering-de]].

### SRL-Laufzeitkomponenten überschreiben

Eine Vue-Komponente in `src/components/` des Projekts ersetzt die SRL-Komponente mit demselben generierten Namen, z. B. ersetzt `src/components/Srl/Page/Dialog.vue` die Komponente `SrlPageDialog`. Das ist der vorgesehene Weg, SRL-Laufzeitkomponenten anzupassen.

> `app.ts` mit `data-autoload` / `src/Autoload.ts` ist eine veraltete Technik. Nicht für neue Komponenten verwenden.

## Beispiel `ld-conf.json`

```json
{
  "name": "paragraph",
  "label": "Paragraph",
  "properties": ["pdf-spacer"]
}
```

## Beispiel-Property (`999.Properties/alignment/properties.json`)

```json
{
  "horizontal-alignment": {
    "label": "Horizontal alignment",
    "type": "select",
    "options": [
      { "caption": "left" },
      { "caption": "center", "value": "srl-horizontal-center" },
      { "caption": "right", "value": "srl-horizontal-right" }
    ]
  }
}
```

## Komponenten verwalten

```bash
npx srl create component        # neue, leere Komponente
npx srl add components          # aus der Bibliothek auswählen
npx srl add groups              # ganze Gruppen hinzufügen
npx srl remove components       # danach: npx srl map
```

Details und Fallstricke der einzelnen Befehle stehen unter [[CLI|CLI-de]].

## Design-Validator

Der Validator läuft nach dem `ldd`-Build. Er schlägt fehl bei:

- doppelten Komponentennamen oder Gruppenlabels,
- Properties, die in `ld-conf.json` verwendet, aber in keiner `properties.json` deklariert sind,
- `allowedParents`, die nicht existieren (`root` ist erlaubt),
- Komponenten ohne Gruppe,
- doppelten oder nicht deklarierten Direktiven,
- `allowedChildren` oder `defaultContent`, die auf fehlende Komponenten verweisen.

Für deklarierte, aber ungenutzte Properties gibt er eine Warnung aus (`component properties […] are unused`). Das als Hinweis zum Aufräumen verstehen.

`srl build` endet auch dann mit Exit-Code 0, wenn der Validator fehlschlägt, und alles nach dem `ldd`-Schritt wird übersprungen. Das Log prüfen (siehe [[Build|Build-de#ergebnis-prüfen]]).

## Bibliothek

Alle Komponenten, die mit dem Paket ausgeliefert werden, stehen in der [[Komponentenbibliothek|Component-Library-de]]. Ihre Optionen stehen in den [[Komponenten-Properties|Component-Properties-de]].
