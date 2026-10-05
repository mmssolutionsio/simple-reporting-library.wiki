# CLI

Run via `npx srl <command>` (or through the npm scripts of the consumer project).

| Command | Description |
|---|---|
| `srl init <folder>` | Creates a new project in `<folder>` |
| `srl prepare` | Copies the `srl/` folder into the project (runs on `postinstall`) |
| `srl create component [group/name]` | Creates a new component (asks for name and group if omitted) |
| `srl create group [name]` | Creates a new component group |
| `srl add components` | Adds predefined components from the library (interactive) |
| `srl add groups` | Adds whole groups from the library (interactive) |
| `srl remove components` | Removes components (interactive) |
| `srl remove groups` | Removes groups (interactive) |
| `srl build [version] [options]` | Production build, see [[Build]] |
| `srl map` | Regenerates all SCSS and Livingdocs entries |
| `srl mapjs` | Regenerates the JS/TS autoload entries |
| `srl beaver` | Regenerates the SCSS modules from `srl.config.json` |
| `srl ddev` | Builds the app for ddev |

## npm scripts in a consumer project

| Script | Runs |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `srl build` |
| `npm run build-app` | `srl build --target app` |
| `npm run build-ldd` | `srl build --target ldd` |
| `npm run build-pdf` | `srl build --target pdf` |
| `npm run build-word` | `srl build --target word` |
| `npm run build-xbrl` | `srl build --target xbrl` |
