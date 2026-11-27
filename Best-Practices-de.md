[English](Best-Practices) · **Deutsch**

# Best Practices

Regeln, die sich in SRL-Projekten bewährt haben. Die Details stehen auf den verlinkten Seiten.

## Regeln

1. **Generierte Dateien nie bearbeiten.** `.srl/`, `srl/`, `.srl/imports/*.scss` und `livingdocs.config.json` werden von `srl prepare`, dem Vite-Plugin und `srl build` neu erzeugt. Die Quellen ändern: Komponentenordner, `ld-conf.json`, `properties.json`, `srl.config.json`, `src/assets/scss/**`. Siehe [[Projektstruktur|Project-Structure-de#generierte-dateien]].
2. **Design-Tokens gehören in die `srl.config.json`**, nicht als feste Werte ins SCSS. `srl.typography-<name>()`, `srl.colors-<name>()`, `srl.spacer-get(<n>)`, `srl.system-size-unit(<n>)` (nur Zahlen ohne Einheit) und `map.get(srl.$meta, …)` verwenden. Einen bestehenden Textstil in der Config ändern, statt ihn im SCSS zu überschreiben. Siehe [[Design-Tokens|Design-Tokens-de]].
3. **Namen identisch halten:** Ordnername ohne Präfix = `name` in `ld-conf.json` = `<name>.html` = BEM-Block `srl-<name>`. Nummernpräfixe legen nur die Reihenfolge fest. Siehe [[Komponenten|Components-de#namen-und-reihenfolge]].
4. **Eine SCSS-Datei pro Target** in `<component>/scss/`. `general.scss` erreicht XBRL nicht; `xbrl.scss` muss `@use 'general';` enthalten. Gemeinsame Web-/Editor-Styles gehören in `web.scss`. Siehe [[Komponenten|Components-de#scss-pro-target]].
5. **Mit `srl.$system-build` verzweigen** (`app`, `editor`, `pdf`, `word`, `xbrl`), wenn eine `general.scss` Target-spezifische Regeln braucht.
6. **Nie `var(--srl-…)` von Hand schreiben in Code, der auch für Word kompiliert wird.** Die Token-Funktionen oder `srl.system-root-style()` verwenden.
7. **Die Build-Ausgabe ist die Wahrheit.** `srl build` endet auch bei Fehlern mit 0. Das Log durchsuchen und prüfen, ob die Dateien in `.output/` neu sind. Siehe [[Build|Build-de#ergebnis-prüfen]].
8. **Die Design-Version nur erhöhen, wenn sich die `livingdocs.config.json` inhaltlich ändert.** Echte Änderungen zusammen mit der Komponentenänderung committen, die sie verursacht hat; eine reine Umsortierung nach einem Library-Update braucht keine neue Version. Siehe [[Build|Build-de#design-version]].
9. **Direkt in `livingdocs/` nur Ordner.** Der Gruppen-Mapper löscht einfache Dateien auf dieser Ebene.
10. **Den Dev-Server neu starten oder `npx srl map` ausführen**, nachdem `ld-conf.json` oder Komponenten-HTML geändert, Komponentenordner oder Target-SCSS-Dateien hinzugefügt oder `srl remove` ausgeführt wurde. Siehe [[Erste Schritte|Getting-Started-de#entwickeln]].
11. **Selbst nach Updates suchen** mit `npm outdated @simple-reporting/base`; der Update-Hinweis des Dev-Servers übersieht Minor- und Major-Versionen.
12. **Nach jeder SCSS- oder Config-Änderung die betroffenen Targets bauen.** `npm run build-pdf` geht schnell; bei Token-Änderungen alle Targets bauen.

## Beispiel: eine Komponente, unterschiedliche Ausgabe pro Kanal

[[Beispiel: Multi-Channel-Akkordeon|Example-Multi-Channel-Accordion-de]] geht die Komponente `accordion` durch: Wrapper nur für den Editor, ein minimales Web-Gerüst für die Vue-Komponente und schlichter Inhalt in PDF, Word und XHTML, alles gesteuert mit `data-remove-from-<target>`.

## Prüfen, ob ein Token oder eine Komponente ungenutzt ist

Ein Token oder eine Komponente erst entfernen, wenn jeder Zugriffsweg geprüft ist. `livingdocs/`, `src/`, die PDF-Skripte und das SCSS und die Komponenten der Library selbst durchsuchen.

Ein Textstil `<name>` kann so verwendet werden:

| Weg | Muster |
|---|---|
| Mixin | `srl.typography-<name>(` |
| Getter-Funktionen | `srl.typography-get-font-size('<name>')` usw. |
| CSS-Variablen | `var(--srl-typo-<name>-…)` in SCSS, Vue, TS oder Inline-Styles |
| Utility-Klasse | `.srl-typo-<name>` in HTML-Templates, Optionen in `properties.json`, Vue, exportierten Inhalten |
| SCSS-Map | `map.get(…$typography…, '<name>')` oder Schleifen über die Map |
| Laufzeit-Config | `useSrlConfig()` (die ganze `srl.config.json` ist ins App-Bundle eingebettet) |

Farben folgen demselben Muster (`srl.colors-<name>()`, `srl.colors-get('<name>')`, `--srl-color-<name>`, `.srl-color-<name>`, `.srl-bg-<name>`), Spacer ebenso (`srl.spacer-get(<n>)`, `--srl-spacer-<n>`, Keys in `spacer.margins.group`).

Bei Komponenten zusätzlich globales SCSS (`src/assets/scss/*.scss`), PDF-`@page`-Regeln (`element(…)`-Namen), `spacer.margins.group` und Skripte nach ihren Klassen durchsuchen.

Danach mit der gebauten Ausgabe prüfen:

1. Alle Targets vor und nach der Änderung bauen.
2. Das CSS als Paare aus Selektor und Deklaration vergleichen. Minifier gruppieren Selektoren um und App-Assets haben gehashte Namen, ein einfacher Text-Diff hilft daher nicht.
3. Nur die Regeln des entfernten Tokens dürfen wegfallen.

Taucht im gebauten CSS ein `var(--srl-typo-<name>-…)` nur innerhalb von `.srl-typo-<name>` auf, ist das die generierte Utility-Klasse, keine echte Verwendung.
