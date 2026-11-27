[English](Project-Structure) · **Deutsch**

# Projektstruktur

Aufbau eines Projekts, das mit `srl init` angelegt wurde:

```
my-report/
├── livingdocs/            # Livingdocs-Komponenten (siehe Komponenten)
├── pdf/                   # PDFreactor-Konfiguration (+ customers/)
├── public/                # statische Dateien
├── src/                   # Vue-App (App.vue, Views, Router, assets/scss, …)
├── srl/                   # von `srl prepare` kopiert, gitignored – nicht bearbeiten
├── .srl/                  # generierte Imports und Plugins – nicht bearbeiten
├── .output/               # Build-Ausgabe
├── srl.config.json        # Design-Tokens (siehe Design-Tokens)
├── livingdocs.config.json # Einstellungen des Livingdocs-Designs
└── vite.config.ts
```

## Generierte Dateien

Diese Dateien erzeugen das Vite-Plugin und `srl map` (neu) – die Quellen ändern, nicht die generierten Dateien:

![Generierung im Dev-Modus](images/dev-pipeline.svg)


| Datei | Generiert aus |
|---|---|
| `srl/**/*.scss` (Config-Module) | `srl.config.json` (beaver) |
| `srl/index.scss` | System-Module + `src/assets/scss/placeholders/**` |
| `.srl/imports/{app,ldd,pdf,word,xbrl}.scss` | `src/assets/scss/*.scss`, Fonts, `scss/`-Dateien der Komponenten |
| Livingdocs-Design-JSON, `.srl/plugins/asyncLdComponent.ts` | `livingdocs/**` |
| `.srl/plugins/asyncSrlComponents.ts`, `.srl/types/components.d.ts` | `src/components/**/*.vue` (globale App-Komponenten) |

**Generierte Dateien nie bearbeiten.** `srl prepare` (bei `npm install`) löscht `.srl/` und legt es neu an und kopiert die `srl/`-Dateien der Library; das Vite-Plugin führt es erneut aus, wenn sich die Paketversion ändert. Änderungen in `.srl/`, `srl/` oder `.srl/imports/*.scss` gehen verloren. Stattdessen die Quellen ändern: Komponentenordner, `ld-conf.json`, `properties.json`, `srl.config.json`, `src/assets/scss/**`.

Auch die `livingdocs.config.json` wird vom `ldd`-Build erzeugt, sie wird aber committet (siehe [[Build|Build-de#design-version]]).

## Inhalte (`public/`)

`public/json/`, `public/html/`, `public/images/` und `public/downloads/` enthalten den Inhaltsexport aus nswow und sind gitignored. Ohne sie hat die Dev-App keine Artikel. Siehe [[Rendering in der Web-App|Web-App-Rendering-de]].

## Aliases

Vom Vite-Plugin gesetzt:

| Alias | Zeigt auf |
|---|---|
| `@` | `src/` |
| `~` | Projekt-Root |
| `#srl` | `.srl/` |
| `#components`, `#composables`, `#plugins`, `#types`, `#utils`, `#imports` | die passenden Ordner in `.srl/` |
| `#ld` | `livingdocs/` |
| `assets` | `src/assets/` |
| `srl` | `srl/` |
| `fa-source`, `fa-font` | Font Awesome Free, oder Pro, wenn `@fortawesome/fontawesome-pro` installiert ist |
