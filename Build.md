# Build

```bash
npx srl build [version] [-t <targets>] [-c <customer>|all] [--no-clean]
```

| Option | Description |
|---|---|
| `version` | Livingdocs design version; prompted if `ldd` is built and no version is given. Written into `package.json`. |
| `-t, --target` | Comma-separated: `app,pdf,word,xbrl,ldd` (default: all) |
| `-c, --customer` | Builds customer-specific PDF output from `pdf/customers/<name>/` (`all` for every customer) |
| `--no-clean` | Keeps `.output/` instead of cleaning it first |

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
