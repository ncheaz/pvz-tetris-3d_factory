# Production Build and Preview Bundle

**Owning Paths:**
- `package.json`
- `vite.config.js`
- `index.html`
- `src/main.js`
- `src/styles/main.css`

## Sub-features

- `npm run build` bundles the Vite app into `dist/` targeting ES2022 with sourcemaps enabled
- `npm run preview` serves the built bundle at `http://127.0.0.1:4173`, or on `PORT`, with strict port enforcement
- The built entry loads hashed JS and CSS assets and reproduces the Lawnfall start screen at `/`

## How to get to it (user POV)

- Entry point: `npm run build`
- Expected outcome: `npm run build` exits 0 and emits `dist/index.html` with hashed JS and CSS assets; after `PORT=4173 npm run preview`, `http://127.0.0.1:4173/` returns 200, displays the Lawnfall start screen (`LAWNFALL`, `Plants vs. Zombies 3D Tetris`, and `PLAY!`), and has zero console errors or failed asset requests.

## Driving it with chrome-devtools-mcp

1. From the repository root run `npm run build` and assert exit code 0 plus generated `dist/index.html` and at least one JS and one CSS asset under `dist/assets/`.
2. Run `PORT=4173 npm run preview`, open `http://127.0.0.1:4173/` in chrome-devtools-mcp, and wait for `#hud-root [data-testid="start-screen"]`.
3. Assert the document title, `.start-screen .game-title` (`LAWNFALL`), and `.start-screen .game-subtitle` (`Plants vs. Zombies 3D Tetris`) text match the start screen, and verify the built JS and CSS asset requests return 200.
4. Assert zero console errors and failed network requests, then save build stdout, `dist/assets/` listing, preview stdout, network log, and screenshot into evidenceDir.

## Gotchas

- `dist/` is gitignored and may be absent or stale in a fresh checkout; always run `npm run build` before preview verification.
- Preview defaults to port 4173 with `strictPort: true`, so an occupied 4173 fails instead of switching ports; set `PORT` consistently for the script and Vite config.
- `npm run build` writes generated files into `dist/`, so run build verification only in a harness-approved environment or disposable copy if strict repository immutability is required.
