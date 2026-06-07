# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Cezzle is a client-only React SPA (Create React App) — a tile pattern configurator with no backend. One dev server is sufficient for full local development.

### Dev server

```bash
BROWSER=none yarn start
```

- Serves on **http://localhost:3000**
- Because `homepage` in `package.json` is set for GitHub Pages, the app is served at **http://localhost:3000/cezzle/** (not the root `/`).
- Static data loads from `/cezzle/data.json`.

### Commands

| Task | Command |
|------|---------|
| Install | `yarn install` |
| Dev | `BROWSER=none yarn start` |
| Build | `yarn build` |
| Lint | `npx eslint src/` |
| Test | `CI=true yarn test --watchAll=false --passWithNoTests` |

There are no test files in the repo; use `--passWithNoTests` for a non-interactive CI run.

### Gotchas

- **ESLint warnings only**: `yarn build` and `npx eslint src/` report warnings (unused vars, exhaustive-deps) but do not fail the build.
- **Missing color assets**: `public/data.json` references `/colors/1.png`–`/colors/6.png`, but `public/colors/` is not committed. Pattern painting may show broken images until those PNGs are added.
- **No Docker, Makefile, or backend** — only Node.js + Yarn are required.
