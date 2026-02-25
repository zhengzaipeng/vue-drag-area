# AGENTS.md

## Cursor Cloud specific instructions

This is a **vue-drag-area** (`vue-dragging`) project — a Vue 2.x drag-and-drop directive plugin. It is a purely client-side library with no backend, database, or external services.

### Services

| Service | Command | Notes |
|---|---|---|
| Dev server (webpack-dev-server) | `yarn dev` | Serves demo at `http://localhost:8080`. Uses `--open --hot` flags. |

### Key commands

- **Install deps**: `yarn install` (lockfile is `yarn.lock`)
- **Dev server**: `yarn dev` (webpack-dev-server with HMR)
- **Production build**: `yarn build` (outputs to `dist/build.js`)
- **Minify plugin**: `yarn build-vue-drag` (produces `vue-drag.min.js`)

### Caveats

- The project uses webpack 3.x and babel 6, which produce deprecation warnings on Node 22 but still function correctly.
- There is no ESLint config file (`.eslintrc`) despite ESLint-related packages being listed in `dependencies`. Linting is not runnable.
- There are no automated tests configured in this project.
- The `demo/demo1.html` file loads Vue and Element UI from CDNs (`unpkg.com`, `cdn.bootcss.com`) and can be opened standalone without the dev server.
