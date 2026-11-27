[English](CLI) · **Deutsch**

# CLI

Die Befehle mit `npx srl <command>` im Projekt-Root ausführen oder über die npm-Scripts des Projekts. `npx srl --help` und `npx srl <command> --help` zeigen die eingebaute Hilfe, `npx srl --version` zeigt die installierte Version.

| Befehl | Kurzbeschreibung |
|---|---|
| [`srl init`](#srl-init) | Neues Projekt anlegen |
| [`srl prepare`](#srl-prepare) | Den Ordner `srl/` ins Projekt kopieren |
| [`srl create`](#srl-create) | Neue Komponente oder Gruppe anlegen |
| [`srl add`](#srl-add) | Komponenten oder Gruppen aus der Bibliothek hinzufügen |
| [`srl remove`](#srl-remove) | Komponenten oder Gruppen entfernen |
| [`srl build`](#srl-build) | Produktions-Build |
| [`srl map`](#srl-map) | SCSS-Imports und das Livingdocs-Design neu erzeugen |
| [`srl beaver`](#srl-beaver) | Die SCSS-Module aus `srl.config.json` neu erzeugen |
| [`srl ddev`](#srl-ddev) | Die App für eine lokale DDEV-Umgebung bauen |

---

## srl init

```bash
npx @simple-reporting/base@latest init <folder>
```

| Argument | Pflicht | Beschreibung |
|---|---|---|
| `<folder>` | ja | Ordner, in dem das Projekt angelegt wird (relativ zum aktuellen Verzeichnis). Darf noch nicht existieren. |

Der Befehl fragt nach dem **Projektnamen**. Standard ist `<folder>`, der Name landet in `package.json`. Danach:
- kopiert er das Projektgerüst,
- installiert er die Basiskomponenten (in der [[Komponentenbibliothek|Component-Library-de]] mit ✅ markiert),
- setzt er den DDEV-Projektnamen,
- schreibt er die `.gitignore`.

Danach `npm install` ausführen.

## srl prepare

```bash
npx srl prepare
```

Keine Argumente. Ersetzt den Ordner `srl/` des Projekts durch die Version aus dem installierten Paket und schreibt `srl/.gitignore`. Läuft automatisch bei `npm install` (`postinstall`), muss also normalerweise nie von Hand aufgerufen werden.

## srl create

```bash
npx srl create component [group/name]
npx srl create group [name]
```

| Argument | Beschreibung |
|---|---|
| `component` \| `group` | Was angelegt wird |
| `[name]` | Optional. Bei Komponenten: `<group>/<name>`, z. B. `020.Text/090.info-box`. Fehlt er, fragt der Befehl danach. |

Bei Komponenten:
- Mit `<group>/<name>` läuft der Befehl ohne Rückfragen. Ist nur der Name angegeben, wird die Gruppe aus einer Liste der vorhandenen Gruppen gewählt.
- Eine Gruppe, die noch nicht existiert, wird mit der Komponente angelegt.
- Die Komponente bekommt `<name>.html`, `ld-conf.json`, eine leere `properties.json` und `scss/{general,web,app,editor,pdf,word,xbrl}.scss`. Danach werden die SCSS-Imports und das Design gemappt.

An die Nummernpräfixe denken. Sie bestimmen die Reihenfolge im Editor und gehören nicht zum Namen (siehe [[Komponenten|Components-de]]).

```bash
npx srl create group 140.Key_Figures
npx srl create component 140.Key_Figures/010.key-figure
```

## srl add

```bash
npx srl add components
npx srl add groups
```

| Argument | Beschreibung |
|---|---|
| `components` | Einzelne Komponenten aus der Bibliothek wählen (interaktive Mehrfachauswahl) |
| `groups` | Ganze Gruppen wählen; alle ihre Komponenten werden hinzugefügt |

Bereits vorhandene Komponenten werden übersprungen und nie überschrieben. Danach werden die SCSS-Imports und das Design neu erzeugt. Die verfügbaren Komponenten stehen in der [[Komponentenbibliothek|Component-Library-de]].

Eine Komponente gilt nur dann als vorhanden, wenn der genaue Pfad `<NNN.Group>/<NNN.name>` übereinstimmt, einschließlich der Nummernpräfixe. Eine umnummerierte oder in eine andere Gruppe verschobene Komponente wird erneut angeboten und würde ein zweites Mal kopiert. Lose Dateien in einem Gruppenordner der Bibliothek (`README.md`, `.gitkeep`) können als Auswahl erscheinen; diese nicht auswählen.

## srl remove

```bash
npx srl remove components
npx srl remove groups
```

| Argument | Beschreibung |
|---|---|
| `components` | Komponenten des Projekts zum Löschen wählen (interaktiv) |
| `groups` | Gruppen des Projekts zum Löschen wählen, einschließlich aller ihrer Komponenten |

Vor dem Löschen fragt der Befehl nach einer Bestätigung.

Nach dem Löschen werden die SCSS-Imports und das Design neu gemappt. Vor dem Entfernen einer Komponente in globalem SCSS, in PDF-`@page`-Regeln und in Scripts nach ihren Klassen suchen (siehe [[Best Practices|Best-Practices-de#prüfen-ob-ein-token-oder-eine-komponente-ungenutzt-ist]]).

## srl build

```bash
npx srl build [version] [-t <targets>] [-c <customer>] [--no-clean]
```

| Argument / Option | Standard | Beschreibung |
|---|---|---|
| `[version]` | wird abgefragt | Version des Livingdocs-Designs, z. B. `1.4.0`. Wird in `package.json` geschrieben. Nur verwendet, wenn `ldd` gebaut wird; fehlt sie, fragt der Befehl danach (Standard: aktuelle Version aus `package.json`). In Scripts und nicht interaktiven Shells immer angeben. Wann sie erhöht wird: siehe [[Build|Build-de#design-version]]. |
| `-t, --target <targets>` | alle | Kommagetrennte Liste der zu bauenden Targets (siehe unten) |
| `-c, --customer <customer>` | – | Baut zusätzlich die kundenspezifischen PDF/XBRL-Dateien aus `pdf/customers/<customer>/`. `all` baut jeden Kundenordner. Funktioniert nur zusammen mit dem Target `pdf`. |
| `--no-clean` | clean | Behält den vorhandenen Ordner `.output/`. Ohne diese Option wird `.output/` zuerst gelöscht. |

### Targets

| Target | Baut | Ausgabe |
|---|---|---|
| `app` | Web-App | `.output/app/`, `.output/app.zip` |
| `pdf` | CSS + JS für PDFreactor | `.output/pdf/` (auch nach `.output/` kopiert) |
| `word` | Word-CSS | `.output/word/` (auch nach `.output/` kopiert) |
| `xbrl` (oder `xhtml`) | XBRL/XHTML-CSS | `.output/xbrl/` (auch nach `.output/` kopiert) |
| `ldd` | Livingdocs-Design inkl. Validierung | `.output/ldd/`, `.output/design.zip` |

Die Fonts werden automatisch gebaut, wenn `pdf` oder `ldd` Teil des Builds ist. Die Reihenfolge der Targets in der Liste spielt keine Rolle. Der Build läuft immer in der festen Reihenfolge, die unter [[Build|Build-de]] beschrieben ist.

### Beispiele

```bash
# Alles; fragt nach der Design-Version
npx srl build

# Alles mit Version, ohne Rückfrage (z. B. in CI)
npx srl build 1.4.0

# Nur die PDF-Dateien
npx srl build -t pdf

# PDF und Word, den Rest von .output/ behalten
npx srl build -t pdf,word --no-clean

# Design für den Editor mit Version
npx srl build 1.4.0 -t ldd

# PDF mit den Dateien eines Kunden oder aller Kunden
npx srl build -t pdf -c acme
npx srl build -t pdf -c all
```

Argumente werden über die npm-Scripts durchgereicht, das funktioniert also auch:

```bash
npm run build -- 1.4.0 -t pdf,word
npm run build-pdf -- --no-clean
```

`--no-clean` hilft, einzelne Targets neu zu bauen, ohne die Ausgabe früherer Builds zu verlieren, z. B. erst `-t ldd` und dann `-t pdf --no-clean`.

### Kunden-Builds (`-c`)

Jeder Ordner in `pdf/customers/` ist ein Kunde (optional `custom.ts`, `custom.scss`, `public/`). Der Kunden-Build:
- kopiert die kompletten Ordner `.output/pdf`, `.output/word` und `.output/xbrl` nach `.output/ldd/`. Wird `ldd` im selben Lauf gebaut, landen sie in `design.zip`,
- baut `custom.ts` als PDF-Entry des Kunden und `custom.scss` **nur für XBRL** (zusammen mit der Basis-`xbrl.scss`),
- schreibt das Ergebnis nach `.output/ldd/pdf/<name>/` (und `.output/ldd/xbrl/<name>/`),
- stellt die `@page`-Regeln des Kunden-CSS (`custom.css` und die CSS-Dateien aus `public/`, in Ladereihenfolge) an den Anfang von `custom.js`. `custom.js` wird immer erzeugt und referenziert, auch bei Kunden nur mit CSS. Zusammen mit der Basis-`pdf.js` deployen (siehe [[PDF|PDF-de#farbschemata-für-seitenreferenzen]]),
- erzeugt eine `pdf-configuration.xml` / `pdf-configuration-debug.xml` für PDFreactor.

Deklariert eine SCSS- oder CSS-Datei des Kunden ein `@font-face`, lässt die Kunden-`xbrl.css` die Textfonts des Projekts (`src/assets/fonts/**`) weg. Font Awesome bleibt.

`<name>` ist der Ordnername bis zum ersten `-`, z. B. `acme-2025` → `acme`.

- `-c all` behandelt **jeden** Eintrag in `pdf/customers/` als Kunden, auch einfache Dateien wie `.gitkeep`. Dort nur Kundenordner ablegen.
- Die `@media`-Blöcke werden aus der Basis-`xbrl.css` entfernt, bevor sie kopiert wird, und ebenso aus der Kunden-`xbrl.css` (siehe [[Build|Build-de#xbrl]]).

Die Konfiguration verweist auf die Design-URL aus `INTERNAL_LDD_URL` oder, wenn diese nicht gesetzt ist, auf die Standard-Design-URL von nswow.

## srl map

```bash
npx srl map
```

Keine Argumente. Erzeugt die SCSS-Imports pro Target (`.srl/imports/*.scss`), das Livingdocs-Design und die Registrierung der Vue-Dateien der Komponenten (`.srl/plugins/asyncLdComponent.ts`) neu. `beaver` läuft dabei nicht. `srl add`, `srl create`, `srl remove` und `npm run dev` erledigen das automatisch. Von Hand ausführen:
- nach dem Hinzufügen oder Entfernen von Komponentendateien, während der Dev-Server nicht läuft,
- nach Änderungen, die der Dev-Server nicht beobachtet (`ld-conf.json`, Komponenten-`.html`, neue Komponentenordner; siehe [[Erste Schritte|Getting-Started-de#entwickeln]]).

## srl beaver

```bash
npx srl beaver
```

Keine Argumente. Erzeugt nur die SCSS-Module aus `srl.config.json` neu (`srl/config.scss`, `srl/colors.scss`, `srl/typography.scss`) und listet die geschriebenen Dateien auf. Siehe [[Design-Tokens|Design-Tokens-de]].

## srl ddev

```bash
npx srl ddev
```

Keine Argumente. Baut die Web-App im Produktionsmodus nach `.output/ddev/` für die lokale DDEV-Umgebung des Projekts.

---

## npm-Scripts in einem Projekt

| Script | Führt aus |
|---|---|
| `npm run dev` | `vite` (Dev-Server) |
| `npm run build` | `srl build` |
| `npm run build-app` | `srl build --target app` |
| `npm run build-ldd` | `srl build --target ldd` |
| `npm run build-pdf` | `srl build --target pdf` |
| `npm run build-word` | `srl build --target word` |
| `npm run build-xbrl` | `srl build --target xbrl` |
| `npm run preview` | `vite preview` (liefert die gebaute App aus) |
| `npm run type-check` | `vue-tsc --build` |
| `npm run test:unit` | `vitest` |
| `npm run lint` / `npm run format` | ESLint / Prettier |
