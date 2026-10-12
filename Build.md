# Build

```bash
npx srl build [version] [-t <targets>] [-c <customer>|all] [--no-clean]
```

All arguments and options are described in [[CLI#srl-build]].

## Order

![Build pipeline](images/build-pipeline.svg)


1. Clean `.output/` (unless `--no-clean`)
2. Fonts (for `pdf` / `ldd`)
3. `app` → `pdf` → `word` → `xbrl`
4. `ldd` – Livingdocs design + validation
5. Customer PDF builds (with `-c`)
6. XBRL finalisation (`@media` stripping)
7. Zips: `design.zip`, `app.zip`

## Targets

Each target sets build variables that SCSS can branch on (`srl.$system-build`, see [[Design Tokens#build-variables]]):

| Command | `srl.$system-build` | Unit | Output |
|---|---|---|---|
| `npm run dev` | `app` (development) | rem | Vite dev server |
| `srl build -t app` | `app` | rem | `.output/app/`, `app.zip` |
| `srl build <version> -t ldd` | `editor` | rem | `.output/ldd/` (`design.json`, assets, fonts), `design.zip`, `v<version>.txt` |
| `srl build -t pdf` | `pdf` | rem | `.output/pdf/pdf.{css,js}` from `src/entries/pdf.ts` (see [[PDF]]) |
| `srl build -t word` | `word` | pt | `.output/word/word.css` |
| `srl build -t xbrl` | `xbrl` | rem | `.output/xbrl/xbrl.css` |

The `ldd` build maps components and properties into `livingdocs.config.json`, sets `name` and `version` from `package.json` and copies the result to `design.json`.

## Output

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

## Design version

The `ldd` build asks for the Livingdocs design version and writes it to `package.json`. In scripts and non-interactive shells, pass it: `npx srl build 1.4.0 -t ldd`.

**Raise the version only when `livingdocs.config.json` changes in content.** Those changes come from component HTML, `ld-conf.json` or `properties.json`. CSS/SCSS and `srl.config.json` changes need no new version; build again with the current version from `package.json`.

An `ldd` build sometimes only reorders `livingdocs.config.json`. Compare the parsed JSON (ignoring `version`) with the committed file and revert pure reorders instead of committing them. Commit real changes together with the component change that caused them.

## XBRL

After the build, **every `@media` block is removed from `xbrl.css`, including `@media print`**. The log lists each removed block. XBRL therefore always renders with the base values of typography, spacer and grid, never with print or breakpoint values.

- `general.scss` is not part of the XBRL build; `xbrl.scss` must `@use 'general';` itself (see [[Components#scss-per-target]]).
- For customer builds (`-c`), the XBRL files are copied before the stripping, so the customer `xbrl.css` still contains the `@media` blocks.

## Fonts

- The font SCSS in `src/assets/fonts/**` is compiled into `app` and `xbrl`.
- `ldd`, `pdf` and `word` instead `@import "<INTERNAL_LDD_URL>/<package name>/<version>/fonts/style.css"`, so their fonts load from the deployed design version.
- `INTERNAL_LDD_URL` defaults to `https://nswow-ld.nswow.ch/designs`. It is also used for the URLs in the customer `pdf-configuration*.xml`.

## Environment files

The build reads these files in this order; the first value found wins:

1. `.env.nswow`
2. `.env.production.local`
3. `.env.production`
4. `.env`

`.env.production.local` is not ignored by the generated `.gitignore` (see [[Known Issues]]).

## Check the result

**`srl build` exits with code 0 even when a Vite build, Sass or the design validator fails.** Before you report a build as successful:

- Scan the log for `Error`, validator messages and Sass `@error` text.
- Check that the expected files in `.output/` exist and are new. A failing validator silently skips everything after the `ldd` step: customer builds, XBRL `@media` stripping, `design.zip` and `app.zip`. A run that "finishes" without a fresh `design.zip` has failed.
