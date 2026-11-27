[English](Web-App-Rendering) · **Deutsch**

# Rendering in der Web-App

Die Web-App rendert **kein** Livingdocs-JSON. nswow liefert das bereits gerenderte Artikel-HTML, und die App kompiliert es zur Laufzeit als Vue-Template.

## Inhaltsdateien

| Ordner | Inhalt |
|---|---|
| `public/html/<locale>/<article name>.html` | Gerendertes Artikel-HTML |
| `public/json/*.json` | Einstellungen, Routing, Menüs und Übersetzungen |
| `public/images/`, `public/downloads/` | Medien des Exports |

Diese Ordner sind gitignored. Ohne sie hat die Dev-App keine Artikel.

Der Export ist die **Web**-Version: `data-remove-from-web` ist bereits angewendet, die Attribute für die anderen Ausgaben sind noch vorhanden. PDF-only-Artikel (Cover, Inhaltsverzeichnis, Kapitel-Cover, Impressum) und PDF-only-Komponenten sind nicht enthalten.

Die App wendet `data-remove-from-web` nicht selbst an, sie verlässt sich auf nswow. Der richtige Ort dafür ist die HTML-Aufbereitung der SRL. Um lokal mit HTML zu testen, das das Attribut noch enthält, in `app.scss` (nicht in `web.scss`, das der Editor mitnutzt) `[data-remove-from-web='complete']` ausblenden und `[data-remove-from-web='transient']` auf `display: contents` setzen, ohne das zu committen.

nswow ergänzt zwei Attribute, die die SRL weder setzt noch liest:

| Attribut | Wo | Bedeutung |
|---|---|---|
| `data-li-document-ref="<id>"` | `span.srl-key-figure`, Einträge im PDF-Inhaltsverzeichnis | Livingdocs-Dokument-id der eingebetteten Kennzahl bzw. des Zielartikels im Inhaltsverzeichnis |
| `data-linked-category="<category page name>"` | `th`/`td` der Notes-Spalte (`notes`) in Finanztabellen | Kategorie, auf die die Zellen verlinken (z. B. `notes_group`). Die Links in den Zellen sind `a.note-link` mit `data-note-target="popup"` |

## Von HTML zu Vue

Die App lädt das Artikel-HTML und kompiliert es mit `vue3-runtime-template` (Aufbereitung in `.srl/utils/html.ts`). Folgen für Komponenten-Templates:

- **Custom Elements werden zu Vue-Komponenten:** `<srl-ld-…>` wird zur Vue-Datei der Komponente aufgelöst (siehe [[Komponenten|Components-de#vue-komponenten]]), SRL-Elemente wie `<srl-category-accordion>` zu den SRL-Laufzeitkomponenten.
- **Einfache Vue-Syntax funktioniert im exportierten HTML:** `v-slot="{ accordion }"`, `:prop="value"`. Ein Element `<template-<name>>` wird zum benannten Slot `<template #<name>>`.
- **Es gilt Vues Whitespace-Behandlung:** Text nur aus Whitespace zwischen Tags, der einen Zeilenumbruch enthält, entfällt; andere Whitespace-Folgen werden zu einem Leerzeichen. (Der Build des Livingdocs-Designs entfernt Whitespace zwischen Tags bereits; siehe [[Komponenten|Components-de#templates]].)
- Inline-`<style>`-Blöcke im HTML werden in ein globales Style-Element verschoben.
- In Tabellenzellen werden Zeilenumbrüche innerhalb von `<span>` zu `<br />`.

## Links

- Interne Links werden zu Router-Links. `./<locale>/home` führt zur Startseite.
- Artikel-Links haben die Form `href="./<locale>/<slug>" data-article-name="<uuid>"`, manche zusätzlich `data-li-document-ref="<Livingdocs id>"`. Im PDF zeigt derselbe Link auf `#srl-article-id-<Livingdocs id>`.
- Links mit `data-note-target="popup"` und `data-article-name="<uuid>"` öffnen den Zielartikel in einem Dialog, statt zu navigieren.

## Laufzeitkomponenten anpassen

Eine Vue-Komponente mit demselben generierten Namen in `src/components/` legen, um eine SRL-Laufzeitkomponente zu ersetzen, z. B. ersetzt `src/components/Srl/Page/Dialog.vue` die Komponente `SrlPageDialog`. Siehe [[Komponenten|Components-de#srl-laufzeitkomponenten-überschreiben]].

## Andere Ausgaben

Derselbe HTML-Export ist die Eingabe für PDF, Word und XBRL. Mit den Attributen `data-remove-from-<target>` Elemente pro Ausgabe filtern, und `data-replace-tag` an jedes `<srl-ld-…>`-Element setzen, das im XHTML bleibt (siehe [[Komponentenbibliothek|Component-Library-de#ausgabespezifisches-markup]]).
