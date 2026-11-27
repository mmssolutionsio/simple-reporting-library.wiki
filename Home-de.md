[English](Home) · **Deutsch**

# Simple Reporting Library

`@simple-reporting/base` ist das Starter-Paket für nswow-Reportprojekte. Es enthält:

- die **`srl`-CLI**: legt Projekte an, mappt sie und baut sie
- ein **Vite-Plugin**: Aliases und Live-Codegenerierung im Dev-Modus
- gemeinsames **SCSS** (Design-Tokens, Typografie, Grid, Farben)
- eine Bibliothek von **Livingdocs-Komponenten**

Ein Projekt (Vue 3 + Vite + Livingdocs), das mit der SRL gebaut wird, erzeugt diese Ausgaben:

| Target | Ausgabe |
|---|---|
| `app` | Web-App (`.output/app.zip`) |
| `ldd` | Livingdocs-Design für den Editor (`.output/design.zip`) |
| `pdf` | CSS/JS für PDFreactor (`.output/pdf/`) |
| `word` | Word-CSS (`.output/word/`) |
| `xbrl` | XBRL/XHTML-CSS (`.output/xbrl/`) |

Das Wiki beschreibt den Stand von Version **1.0.60**.

## Seiten

- [[Erste Schritte|Getting-Started-de]]
- [[CLI|CLI-de]]
- [[Projektstruktur|Project-Structure-de]]
- [[Komponenten|Components-de]]
  - [[Komponentenbibliothek|Component-Library-de]]
  - [[Komponenten-Properties|Component-Properties-de]]
  - [[Rendering in der Web-App|Web-App-Rendering-de]]
- [[Design-Tokens|Design-Tokens-de]]
  - [[Utility-Klassen|Utility-Classes-de]]
  - [[SCSS-Mixins und -Funktionen|SCSS-Mixins-and-Functions-de]]
  - [[SCSS-Platzhalter|SCSS-Placeholders-de]]
- [[Build|Build-de]]
  - [[PDF|PDF-de]]
- [[Best Practices|Best-Practices-de]]
  - [[Beispiel: Multi-Channel-Akkordeon|Example-Multi-Channel-Accordion-de]]
- [[Bekannte Probleme|Known-Issues-de]]
- [[Mitmachen|Contributing-de]]
