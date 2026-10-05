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

Each target sets build variables (`build` = app | editor | pdf | word | xbrl, size unit `rem`, or `pt` for Word) that SCSS can branch on.

## Output

```
.output/
├── app.zip
├── design.zip
├── pdf/
├── word/
└── xbrl/
```
