# Bootstrap Landing Screen

**Owning Paths:**
- `index.html`
- `src/main.js`
- `src/styles/main.css`

## Sub-features

- Full-viewport app shell exposing `#app[data-testid='app-root']`, `#canvas-container[data-testid='canvas-container']`, and `#hud-root[data-testid='hud-root']`
- Client-side bootstrap that injects `main.boot-banner` into `#hud-root` with heading `Lawnfall: Plants vs. Zombies 3D Tetris` and paragraph `Bootstrap ready.`
- Lawn-gradient viewport background with fixed layered positioning for the canvas container (`z-index: 1`) and HUD root (`z-index: 10`), while `.boot-banner` re-enables pointer events

## How to get to it (user POV)

- Entry point: `/`
- Expected outcome: Navigating to `http://127.0.0.1:5173/` returns 200 HTML whose title and visible `#hud-root .boot-banner` content exactly show `Lawnfall: Plants vs. Zombies 3D Tetris` and `Bootstrap ready.`, all three mount points exist, and there are zero console errors or failed requests.

## Driving it with chrome-devtools-mcp

1. From the repository root run `npm run dev` and open `http://127.0.0.1:5173/` in the chrome-devtools-mcp browser.
2. Wait for `#hud-root .boot-banner` to be visible; assert `document.title === 'Lawnfall: Plants vs. Zombies 3D Tetris'` and `.boot-banner h1` has the same text.
3. Assert `.boot-banner p` text is exactly `Bootstrap ready.`, and that `#app[data-testid='app-root']`, `#canvas-container[data-testid='canvas-container']`, and `#hud-root[data-testid='hud-root']` each resolve to exactly one element.
4. Assert computed styles show `#canvas-container` and `#hud-root` are fixed and full-viewport, `#hud-root` has `z-index: 10` and `pointer-events: none`, and `.boot-banner` has `pointer-events: auto` and is visible in the viewport.
5. Assert zero console errors and zero failed network requests, then save a full-page screenshot and DOM snapshot into evidenceDir.

## Gotchas

- The README advertises plant-themed tetrominoes, zombies, Sun currency, audio, almanac, and leaderboard features, but none are implemented; the only rendered UI is the bootstrap banner.
- `#canvas-container` is an empty div and no Three.js scene is created; `three` is declared in `package.json` but never imported by `src/main.js`.
- `#hud-root` has `pointer-events: none`; only `.boot-banner` opts back in with `pointer-events: auto`.
- The directories `src/audio`, `src/engine`, `src/modes`, `src/scene`, and `src/ui` exist but are empty.
