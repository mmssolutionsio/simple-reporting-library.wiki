# Components

This page explains how a component is built. For the components that ship with the package, see [[Component Library]].

Livingdocs components live in `livingdocs/` of the project:

```
livingdocs/
└── <NNN.Group>/
    └── <NNN.component-name>/
        ├── ld-conf.json        # name, label, properties
        ├── <name>.html         # Livingdocs component markup
        ├── <Name>.vue          # optional – registered as async SrlLd<Name>
        ├── app.ts              # optional – runtime class, autoloaded
        ├── properties.json     # optional – component properties (.json/.js/.ts)
        └── scss/
            ├── general.scss    # all targets except xbrl
            ├── app.scss
            ├── editor.scss     # Livingdocs editor (ldd)
            ├── ldd.scss
            ├── pdf.scss
            ├── word.scss
            └── xbrl.scss
```

- Numeric prefixes (`010.`, `020.` …) control the order and are stripped from names.
- `999.Properties/` holds shared properties that components reference by name in `ld-conf.json`.

## Example `ld-conf.json`

```json
{
  "name": "paragraph",
  "label": "Paragraph",
  "properties": ["pdf-spacer"]
}
```

## Example property (`999.Properties/alignment/properties.json`)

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

## Managing components

```bash
npx srl create component        # new, empty component
npx srl add components          # pick from the library
npx srl add groups              # add whole groups
npx srl remove components
```

## Library

All components that ship with the package are listed in [[Component Library]]. Their options are listed in [[Component Properties]].
