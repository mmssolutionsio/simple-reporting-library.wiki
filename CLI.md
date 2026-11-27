**English** · [Deutsch](CLI-de)

# CLI

Run the commands with `npx srl <command>` in the project root, or through the npm scripts of the project. `npx srl --help` and `npx srl <command> --help` show the built-in help, and `npx srl --version` shows the installed version.

| Command | Short description |
|---|---|
| [`srl init`](#srl-init) | Create a new project |
| [`srl prepare`](#srl-prepare) | Copy the `srl/` folder into the project |
| [`srl create`](#srl-create) | Create a new component or group |
| [`srl add`](#srl-add) | Add components or groups from the library |
| [`srl remove`](#srl-remove) | Remove components or groups |
| [`srl build`](#srl-build) | Production build |
| [`srl map`](#srl-map) | Regenerate SCSS imports and the Livingdocs design |
| [`srl beaver`](#srl-beaver) | Regenerate the SCSS modules from `srl.config.json` |
| [`srl ddev`](#srl-ddev) | Build the app for a local DDEV environment |

---

## srl init

```bash
npx @simple-reporting/base@latest init <folder>
```

| Argument | Required | Description |
|---|---|---|
| `<folder>` | yes | Folder to create the project in (relative to the current directory). Must not exist yet. |

You are asked for the **project name**, which defaults to `<folder>` and is written to `package.json`. Then the command:
- copies the project skeleton,
- installs the base components (marked ✅ in [[Component Library]]),
- sets the DDEV project name,
- writes `.gitignore`.

Run `npm install` afterwards.

## srl prepare

```bash
npx srl prepare
```

No arguments. Replaces the project's `srl/` folder with the version from the installed package and writes `srl/.gitignore`. Runs automatically on `npm install` (`postinstall`), so you normally never call it yourself.

## srl create

```bash
npx srl create component [group/name]
npx srl create group [name]
```

| Argument | Description |
|---|---|
| `component` \| `group` | What to create |
| `[name]` | Optional. For components: `<group>/<name>`, e.g. `020.Text/090.info-box`. If omitted, you are asked for it. |

For components:
- With `<group>/<name>`, the command runs without questions. If only the name is given, you pick the group from a list of the existing groups.
- A group that does not exist yet is created with the component.
- The component gets `<name>.html`, `ld-conf.json`, an empty `properties.json` and `scss/{general,web,app,editor,pdf,word,xbrl}.scss`. Then the SCSS imports and the design are mapped.

Remember the numeric prefixes. They define the order in the editor and are not part of the name (see [[Components]]).

```bash
npx srl create group 140.Key_Figures
npx srl create component 140.Key_Figures/010.key-figure
```

## srl add

```bash
npx srl add components
npx srl add groups
```

| Argument | Description |
|---|---|
| `components` | Pick single components from the library (interactive multi-select) |
| `groups` | Pick whole groups; all of their components are added |

Already existing components are skipped and never overwritten. The SCSS imports and the design are regenerated afterwards. The available components are listed in [[Component Library]].

A component counts as existing only if the exact path `<NNN.Group>/<NNN.name>` matches, including the number prefixes. If you renumbered a component or moved it to another group, it is offered again and would be copied a second time. Loose files in a group folder of the library (`README.md`, `.gitkeep`) can show up as choices; do not select them.

## srl remove

```bash
npx srl remove components
npx srl remove groups
```

| Argument | Description |
|---|---|
| `components` | Pick components of the project to delete (interactive) |
| `groups` | Pick groups of the project to delete, including all their components |

You are asked for confirmation before anything is deleted.

The SCSS imports and the design are mapped again after the deletion. Before you remove a component, search for its classes in global SCSS, PDF `@page` rules and scripts (see [[Best Practices#checking-whether-a-token-or-component-is-unused]]).

## srl build

```bash
npx srl build [version] [-t <targets>] [-c <customer>] [--no-clean]
```

| Argument / option | Default | Description |
|---|---|---|
| `[version]` | prompted | Version of the Livingdocs design, e.g. `1.4.0`. Written to `package.json`. Only used when `ldd` is built; if missing, you are asked (default: current `package.json` version). Always pass it in scripts and non-interactive shells. When to raise it: see [[Build#design-version]]. |
| `-t, --target <targets>` | all | Comma-separated list of targets to build (see below) |
| `-c, --customer <customer>` | – | Additionally builds the customer-specific PDF/XBRL files from `pdf/customers/<customer>/`. `all` builds every customer folder. Only works together with the `pdf` target. |
| `--no-clean` | clean | Keeps the existing `.output/` folder. Without this option, `.output/` is deleted first. |

### Targets

| Target | Builds | Output |
|---|---|---|
| `app` | Web app | `.output/app/`, `.output/app.zip` |
| `pdf` | CSS + JS for PDFreactor | `.output/pdf/` (also copied to `.output/`) |
| `word` | Word CSS | `.output/word/` (also copied to `.output/`) |
| `xbrl` (or `xhtml`) | XBRL/XHTML CSS | `.output/xbrl/` (also copied to `.output/`) |
| `ldd` | Livingdocs design incl. validation | `.output/ldd/`, `.output/design.zip` |

Fonts are built automatically if `pdf` or `ldd` is part of the build. The order of the targets in the list does not matter. The build always runs in the fixed order shown in [[Build]].

### Examples

```bash
# Everything; asks for the design version
npx srl build

# Everything with a version, no prompt (e.g. in CI)
npx srl build 1.4.0

# Only the PDF files
npx srl build -t pdf

# PDF and Word, keep the rest of .output/
npx srl build -t pdf,word --no-clean

# Design for the editor with version
npx srl build 1.4.0 -t ldd

# PDF with the files of one customer, or of all customers
npx srl build -t pdf -c acme
npx srl build -t pdf -c all
```

Arguments are passed through the npm scripts, so this also works:

```bash
npm run build -- 1.4.0 -t pdf,word
npm run build-pdf -- --no-clean
```

`--no-clean` is useful to rebuild single targets without losing the output of earlier builds, e.g. first `-t ldd` and then `-t pdf --no-clean`.

### Customer builds (`-c`)

Each folder in `pdf/customers/` is one customer (optional `custom.ts`, `custom.scss`, `public/`). The customer build:
- copies the whole `.output/pdf`, `.output/word` and `.output/xbrl` into `.output/ldd/`. If `ldd` is built in the same run, they end up in `design.zip`,
- builds `custom.ts` as the customer's PDF entry and `custom.scss` **only for XBRL** (together with the base `xbrl.scss`),
- writes the result to `.output/ldd/pdf/<name>/` (and `.output/ldd/xbrl/<name>/`),
- prepends the `@page` rules of the customer CSS (`custom.css` and the CSS files from `public/`, in load order) to `custom.js`. `custom.js` is always created and referenced, also for customers with CSS only. Deploy it together with the base `pdf.js` (see [[PDF#page-reference-color-schemes]]),
- generates a `pdf-configuration.xml` / `pdf-configuration-debug.xml` for PDFreactor.

If any SCSS or CSS file of the customer declares an `@font-face`, the customer `xbrl.css` leaves out the project's text fonts (`src/assets/fonts/**`). Font Awesome stays.

`<name>` is the folder name up to the first `-`, e.g. `acme-2025` → `acme`.

- `-c all` treats **every** entry of `pdf/customers/` as a customer, also plain files like `.gitkeep`. Keep only customer folders there.
- The `@media` blocks are stripped from the base `xbrl.css` before it is copied, and from the customer `xbrl.css` as well (see [[Build#xbrl]]).

The configuration points to the design URL from `INTERNAL_LDD_URL`, or to the default nswow design URL if that is not set.

## srl map

```bash
npx srl map
```

No arguments. Regenerates the SCSS imports per target (`.srl/imports/*.scss`), the Livingdocs design and the registration of the component Vue files (`.srl/plugins/asyncLdComponent.ts`). It does not run `beaver`. `srl add`, `srl create`, `srl remove` and `npm run dev` do this automatically. Run it by hand:
- after adding or removing component files while the dev server is not running,
- after changes the dev server does not watch (`ld-conf.json`, component `.html`, new component folders; see [[Getting Started#develop]]).

## srl beaver

```bash
npx srl beaver
```

No arguments. Regenerates only the SCSS modules from `srl.config.json` (`srl/config.scss`, `srl/colors.scss`, `srl/typography.scss`) and lists the written files. See [[Design Tokens]].

## srl ddev

```bash
npx srl ddev
```

No arguments. Builds the web app in production mode to `.output/ddev/` for the project's local DDEV environment.

---

## npm scripts in a project

| Script | Runs |
|---|---|
| `npm run dev` | `vite` (dev server) |
| `npm run build` | `srl build` |
| `npm run build-app` | `srl build --target app` |
| `npm run build-ldd` | `srl build --target ldd` |
| `npm run build-pdf` | `srl build --target pdf` |
| `npm run build-word` | `srl build --target word` |
| `npm run build-xbrl` | `srl build --target xbrl` |
| `npm run preview` | `vite preview` (serves the built app) |
| `npm run type-check` | `vue-tsc --build` |
| `npm run test:unit` | `vitest` |
| `npm run lint` / `npm run format` | ESLint / Prettier |
