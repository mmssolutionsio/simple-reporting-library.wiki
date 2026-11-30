[English](Known-Issues) · **Deutsch**

# Bekannte Probleme

Fehler und überraschendes Verhalten von `@simple-reporting/base`, Stand Version **1.0.60**, mit Workarounds. Einen Eintrag entfernen, sobald er in der Library behoben ist.

## CLI

| Problem | Workaround |
|---|---|
| `srl add` vergleicht den exakten Pfad samt Nummernpräfixen. Eine umnummerierte oder verschobene Komponente wird erneut angeboten und würde doppelt kopiert. Lose Dateien in Gruppenordnern der Library erscheinen als Auswahl. | Keine Komponenten auswählen, die schon unter einem anderen Pfad vorhanden sind, und keine Dateien wie `README.md`. |
| Der Update-Hinweis des Dev-Servers vergleicht Versionen falsch und zeigt nie Minor- oder Major-Updates an. | `npm outdated @simple-reporting/base` |

## Build

| Problem | Workaround |
|---|---|
| `srl build` endet mit Exit-Code 0, auch wenn ein Vite-Build, Sass oder der Design-Validator fehlschlägt. | Das Log nach `Error`, Meldungen des Validators und `@error`-Texten durchsuchen. |
| Ein fehlschlagender Design-Validator überspringt stillschweigend alles nach dem `ldd`-Schritt: das Entfernen der XBRL-`@media`-Blöcke, Kunden-Builds, `design.zip`, `app.zip`. | Prüfen, ob `.output/design.zip` und die anderen erwarteten Dateien existieren und neu sind. |
| `srl build -t ldd` ohne Version fragt interaktiv nach und blockiert Skripte. | Die Version mitgeben: `npx srl build <version> -t ldd`. |
| `-c all` behandelt jeden Eintrag in `pdf/customers/` als Kunden, auch Dateien wie `.gitkeep`. | In `pdf/customers/` nur Kundenordner ablegen. |

## Projekt-Setup

| Problem | Workaround |
|---|---|
| Das Vite-Plugin überwacht weder `ld-conf.json` noch Komponenten-`.html`-Dateien oder neue Komponentenordner. | `npm run dev` neu starten oder `npx srl map` ausführen. |

## SCSS

| Problem | Workaround |
|---|---|
| `srl.typography-get-font-weight`, `-get-letter-spacing` und `-get-text-transform` prüfen den Namen nicht und geben stillschweigend `var(--…, unset)` zurück. | Die übergebenen Namen genau prüfen. |
| `color`, `letter-spacing` oder `text-transform` in einem `media`-Block der Typografie brechen den Sass-Build. | In `media` nur Font-, Line-Height- und Margin-Werte überschreiben. |
| `srl.grid-col($span, $bp)` und `srl.grid-offset($offset, $bp)` gelten nur innerhalb von `$bp`, nicht ab `$bp` aufwärts. | In `srl.grid-media-up($bp)` einschließen. |
| Doppelte `name`s in `colors` oder `typography` überschreiben sich stillschweigend gegenseitig. Doppelte Property-Keys werden ebenfalls nicht gemeldet; seit 1.0.58 gewinnt immer die Datei, die in sortierter Pfad-Reihenfolge zuletzt kommt. | Namen eindeutig halten. |

## Behoben

Behoben in 1.0.55: `srl create component` mit einer neuen Gruppe (`EEXIST`), `srl remove` mappte vor dem Löschen, der Tippfehler `/**/*.lcoal` in der `.gitignore`, der doppelte Bindestrich in `srl.grid-get-breakpoint()` und Gruppenlabels mit mehr als einem `_`. Projekte, die mit einer älteren Version angelegt wurden, haben eventuell noch `/**/*.lcoal` in der `.gitignore`; in `/**/*.local` ändern.

Behoben in 1.0.58: Die Reihenfolge der generierten `livingdocs.config.json` ändert sich zwischen zwei Läufen nicht mehr.

Behoben in 1.0.59: Das XBRL-CSS in `.output/ldd/xbrl` (Basis und Customer) enthält keine `@media`-Regeln mehr.
