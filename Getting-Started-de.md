[English](Getting-Started) · **Deutsch**

# Erste Schritte

Voraussetzungen: Node.js >= 22.14, npm >= 10.9. (Die `srl`-CLI selbst läuft mit 22.12, das erzeugte Projekt deklariert in seinen `engines` aber `>=22.14`.)

## Projekt anlegen

```bash
npx @simple-reporting/base@latest init my-report
cd my-report
npm install
```

`init` kopiert das Projektgerüst, installiert die Basiskomponenten nach `livingdocs/` und schreibt eine `.gitignore`. `npm install` löst `postinstall` → `srl prepare` aus, das den Ordner `srl/` ins Projekt kopiert.

Die Web-App zeigt erst Inhalte, wenn der nswow-Export nach `public/{json,html,images,downloads}` kopiert wurde. Diese Ordner sind per `.gitignore` ausgeschlossen. Siehe [[Rendering in der Web-App|Web-App-Rendering-de]].

## Entwickeln

```bash
npm run dev
```

Startet den Vite-Dev-Server. Das SRL-Vite-Plugin erzeugt die SCSS-Module neu, wenn sich `srl.config.json` ändert, und die SCSS-Imports, das Livingdocs-Design und die Registrierung der Vue-Komponenten, wenn sich Komponentendateien ändern.

Der Dev-Server erkennt **nicht** jede Änderung. `npm run dev` neu starten oder `npx srl map` ausführen, nachdem:

- eine `ld-conf.json` oder eine `.html`-Datei einer Komponente geändert wurde,
- ein neuer Komponentenordner hinzugekommen ist,
- in einer Komponente eine Target-SCSS-Datei (`general`, `app`, `editor`, `ldd`, `pdf`, `word`, `xbrl.scss`) hinzugefügt oder entfernt wurde. Änderungen *innerhalb* bestehender SCSS-Dateien werden erkannt.

Nach einem Update von `@simple-reporting/base` den Dev-Server neu starten. Er führt dann erneut `srl prepare` aus.

## Build

```bash
npm run build
```

Targets und Optionen siehe [[Build|Build-de]].
