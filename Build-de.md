[English](Build) · **Deutsch**

# Build

```bash
npx srl build [version] [-t <targets>] [-c <customer>|all] [--no-clean]
```

Alle Argumente und Optionen stehen unter [[CLI|CLI-de#srl-build]].

## Reihenfolge

![Build-Pipeline](images/build-pipeline.svg)


1. `.output/` leeren (außer mit `--no-clean`)
2. Fonts (für `pdf` / `ldd`)
3. `app` → `pdf` → `word` → `xbrl`
4. `ldd` – Livingdocs-Design + Validierung
5. XBRL-Abschluss (`@media` entfernen)
6. Kunden-PDF-Builds (mit `-c`)
7. Zips: `design.zip`, `app.zip`

## Targets

Jedes Target setzt Build-Variablen, nach denen SCSS verzweigen kann (`srl.$system-build`, siehe [[Design-Tokens|Design-Tokens-de#build-variablen]]):

| Befehl | `srl.$system-build` | Einheit | Ausgabe |
|---|---|---|---|
| `npm run dev` | `app` (development) | rem | Vite-Dev-Server |
| `srl build -t app` | `app` | rem | `.output/app/`, `app.zip` |
| `srl build <version> -t ldd` | `editor` | rem | `.output/ldd/` (`design.json`, Assets, Fonts), `design.zip`, `v<version>.txt` |
| `srl build -t pdf` | `pdf` | rem | `.output/pdf/pdf.{css,js}` aus `src/entries/pdf.ts` (siehe [[PDF|PDF-de]]) |
| `srl build -t word` | `word` | pt | `.output/word/word.css` |
| `srl build -t xbrl` | `xbrl` | rem | `.output/xbrl/xbrl.css` |

Der `ldd`-Build mappt Komponenten und Properties in die `livingdocs.config.json`, setzt `name` und `version` aus der `package.json` und kopiert das Ergebnis nach `design.json`. Sein Stylesheet enthält außerdem die gemeinsamen Editor-Styles des Pakets (siehe [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de#editor]]).

## Ausgabe

```
.output/
├── app/
├── app.zip
├── ldd/
├── design.zip
├── pdf/
├── word/
└── xbrl/
```

## Design-Version

Der `ldd`-Build fragt nach der Version des Livingdocs-Designs und schreibt sie in die `package.json`. In Skripten und nicht interaktiven Shells die Version mitgeben: `npx srl build 1.4.0 -t ldd`.

**Die Version nur erhöhen, wenn sich die `livingdocs.config.json` inhaltlich ändert.** Solche Änderungen kommen aus dem Komponenten-HTML, aus `ld-conf.json` oder `properties.json`. Änderungen an CSS/SCSS und `srl.config.json` brauchen keine neue Version; mit der aktuellen Version aus der `package.json` neu bauen.

Seit 1.0.58 sortiert der Mapper Gruppen, Komponenten und Properties nach Namen, die `livingdocs.config.json` hat daher auf jedem Rechner dieselbe Reihenfolge. Der erste `ldd`-Build nach einem Update von einer älteren Version kann die Datei einmal umsortieren; diese Umsortierung für sich committen, ohne neue Design-Version. Vor 1.0.58 das geparste JSON (ohne `version`) mit der committeten Datei vergleichen und reine Umsortierungen verwerfen. Echte Änderungen zusammen mit der Komponentenänderung committen, die sie verursacht hat.

## XBRL

Nach dem Build wird **jeder `@media`-Block aus der `xbrl.css` entfernt, auch `@media print`**. Das Log listet jeden entfernten Block. XBRL wird deshalb immer mit den Basiswerten von Typografie, Spacer und Grid dargestellt, nie mit Print- oder Breakpoint-Werten.

- `general.scss` ist nicht Teil des XBRL-Builds; `xbrl.scss` muss selbst `@use 'general';` enthalten (siehe [[Komponenten|Components-de#scss-pro-target]]).
- Kunden-Builds (`-c`) kopieren die bereits bereinigte `xbrl.css`, und auch die Kunden-`xbrl.css` wird bereinigt (seit 1.0.59; vorher enthielten beide noch die `@media`-Blöcke).

## Fonts

- Das Font-SCSS in `src/assets/fonts/**` wird in `app` und `xbrl` kompiliert.
- `ldd`, `pdf` und `word` binden stattdessen `@import "<INTERNAL_LDD_URL>/<package name>/<version>/fonts/style.css"` ein, ihre Fonts laden also aus der deployten Design-Version.
- `INTERNAL_LDD_URL` ist standardmäßig `https://nswow-ld.nswow.ch/designs`. Die Variable wird auch für die URLs in den Kunden-`pdf-configuration*.xml` verwendet.

## Environment-Dateien

Der Build liest diese Dateien in dieser Reihenfolge; der erste gefundene Wert gilt:

1. `.env.nswow`
2. `.env.production.local`
3. `.env.production`
4. `.env`

Die generierte `.gitignore` ignoriert `*.local`, `.env.production.local` bleibt also lokal.

## Ergebnis prüfen

**`srl build` endet mit Exit-Code 0, auch wenn ein Vite-Build, Sass oder der Design-Validator fehlschlägt.** Bevor ein Build als erfolgreich gilt:

- Das Log nach `Error`, Meldungen des Validators und Sass-`@error`-Texten durchsuchen.
- Prüfen, ob die erwarteten Dateien in `.output/` existieren und neu sind. Ein fehlschlagender Validator überspringt stillschweigend alles nach dem `ldd`-Schritt: das Entfernen der XBRL-`@media`-Blöcke, Kunden-Builds, `design.zip` und `app.zip`. Ein Lauf, der ohne neue `design.zip` „fertig“ wird, ist fehlgeschlagen.
