# Getting Started

Requirements: Node.js >= 22.14, npm >= 10.9. (The `srl` CLI itself runs on 22.12, but the generated project declares `>=22.14` in its `engines`.)

## Create a project

```bash
npx @simple-reporting/base@latest init my-report
cd my-report
npm install
```

`init` copies the project skeleton, installs the base components into `livingdocs/` and writes a `.gitignore`. `npm install` triggers `postinstall` → `srl prepare`, which copies the `srl/` folder into the project.

Add `/.env*.local` to the generated `.gitignore` (see [[Known Issues]]).

The web app shows content only after the nswow export has been copied to `public/{json,html,images,downloads}`. These folders are gitignored. See [[Web App Rendering]].

## Develop

```bash
npm run dev
```

Starts the Vite dev server. The SRL Vite plugin regenerates the SCSS modules when `srl.config.json` changes, and the SCSS imports, the Livingdocs design and the Vue component registrations when component files change.

The dev server does **not** pick up every change. Restart `npm run dev` or run `npx srl map` after you:

- change an `ld-conf.json` or a component `.html` file,
- add a new component folder,
- add or remove a target SCSS file (`general`, `app`, `editor`, `ldd`, `pdf`, `word`, `xbrl.scss`) in a component. Changes *inside* existing SCSS files are picked up.

After updating `@simple-reporting/base`, restart the dev server. It then runs `srl prepare` again.

## Build

```bash
npm run build
```

See [[Build]] for targets and options.
