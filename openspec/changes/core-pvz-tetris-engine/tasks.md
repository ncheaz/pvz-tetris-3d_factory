# Tasks: Core PvZ 3D Tetris Engine, Scene & HUD

## 1. Pure Tetris & SRS Foundation

- [x] **1.1 Implement PvZ plant tetromino metadata, seeded 7-bag generator, and SRS rotation/T-Spin engine**
  - Scope: `src/engine/constants.js` (new), `src/engine/tetrominoes.js` (new), `src/engine/srs.js` (new), `tests/engine-srs.test.js` (new)
  - Change: Define the 10x22 well constants, all 7 Plants vs. Zombies plant tetrominoes (Peashooter I, Wall-Nut O, Sunflower T, Chomper S, Cherry Bomb Z, Snow Pea J, Torchwood L) across 4 rotation states, a deterministic seeded 7-bag randomizer, full SRS wall-kick tables (`JLSTZ` and `I`), and the T-Spin corner classifier, with zero imports of `three`, `src/scene`, or `src/ui`.
  - Done when:
    - `npx vitest run tests/engine-srs.test.js` exits 0 with passing tests for 7-bag completeness, all 7 tetromino rotations, left/right wall kicks for `I` and `T`, and T-Spin Full/Mini detection
    - `rg "from ['\"]three|src/scene|src/ui" src/engine/` returns no matches
  - Stop and hand off if:
    - Any requirement in `design.md` Section 2.1-2.3 directly contradicts `specs/tetris-engine/spec.md`

## 2. Full Tetris + PvZ Lawn Defense Simulation

- [x] **2.1 Implement headless GameEngine with zombie waves, Sun economy, power-ups, and lawnmowers**
  - Scope: `src/engine/zombies.js` (new), `src/engine/gameEngine.js` (new), `tests/engine-game.test.js` (new)
  - Change: Implement the complete deterministic `GameEngine` and 5-lane PvZ zombie wave system (Basic, Conehead, Buckethead, Flag zombies; line-clear pea/frost/cherry volleys; Sun currency; Cherry Bomb, Ice-Shroom, and Jalapeno power-ups; 2 lawnmowers; Hold, Next 4 queue, ghostY, lock delay, scoring, combos, B2B, Perfect Clear; Adventure/Zen/Blitz modes; event bus and `getSnapshot()`).
  - Done when:
    - `npx vitest run tests/engine-game.test.js` exits 0 with tests proving movement/hard-drop/ghostY alignment, Hold lock/unlock, Single/Double/Triple/Tetris + Combo + B2B scoring, zombie spawn/advance/volley damage, Sun award + all 3 power-ups (`cherryBomb`, `iceShroom`, `jalapeno`), lawnmower save, and both `zombies` and `topout` game-over states
    - `rg "from ['\"]three|src/scene|src/ui" src/engine/` returns no matches
  - Stop and hand off if:
    - A required event name or snapshot field in `design.md` Section 2.6 conflicts with `specs/pvz-lawn-defense/spec.md`

## 3. Three.js 3D Backyard Lawn & Visual Effects

- [x] **3.1 Build procedural CanvasTextures, 3D backyard lawn, planter Tetris well, animated zombies, projectiles, and particle VFX**
  - Scope: `src/scene/textures.js` (new), `src/scene/entities.js` (new), `src/scene/particles.js` (new), `src/scene/lawnScene.js` (new), `tests/scene-textures.test.js` (new)
  - Change: Create procedural plant/grass/wood texture generators (safe in Node without DOM via canvas feature detection), 3D Three.js backyard lawn with house porch, fence, clouds, glowing sun, recessed 10x20 garden-planter well, beveled textured 3D plant blocks, translucent ghost piece, animated 3D zombies with distinct hats and HP bars, 3D Peashooter defenders, 3D lawnmowers, flying 3D pea/snow-pea projectiles, particle bursts, 3 camera presets (`classic`, `isometric`, `dramatic`), `preserveDrawingBuffer: true`, `getAtmosphereHooks()`, and a graceful 2D fallback canvas if WebGL context creation fails.
  - Done when:
    - `npx vitest run tests/scene-textures.test.js` exits 0 confirming texture specs, color palettes for all 7 plants, camera presets list, and safe fallback behavior
    - `npm run build` exits 0 with zero bundler errors
  - Stop and hand off if:
    - The installed `three` package is missing core APIs (`WebGLRenderer`, `CanvasTexture`, `PCFSoftShadowMap`, `ACESFilmicToneMapping`)

## 4. PvZ Seed-Packet HUD, Controls & App Wiring

- [x] **4.1 Build PvZ Seed-Packet HUD, keyboard/pointer controller, styles, and wire `src/main.js` with extension hooks**
  - Scope: `src/ui/hud.js` (new), `src/ui/controls.js` (new), `src/styles/main.css`, `src/main.js`, `tests/ui-hud.test.js` (new)
  - Change: Build the PvZ wooden/parchment HUD (`start-screen`, mode buttons, `gameplay-hud`, top Seed-Bank with Sun counter, 3 clickable power-up packets, wave bar, `hud-extensions` slot, left Hold/stats sidebar, right Next 4/threat/action-banner sidebar, `pause-overlay`, `gameover-overlay`), DAS/ARR keyboard + button controller, polished PvZ CSS, and `src/main.js` wiring `GameEngine`, `LawnScene`, `GameHud`, `InputController`, `localStorage` high score, `window.__PVZ_TETRIS__` telemetry hook, and `// @extension:audio` + `// @extension:modes-atmosphere` hooks.
  - Done when:
    - `npx vitest run tests/ui-hud.test.js` exits 0 (using jsdom environment pragma `// @vitest-environment jsdom`) verifying start screen -> gameplay HUD transition, power-up button state updates, pause/resume toggle, gameover overlay rendering, and presence of `[data-testid="hud-extensions"]`
    - `rg "from ['\"]three" src/ui/` returns no matches
    - `npm run build` exits 0
  - Stop and hand off if:
    - Required `data-testid` identifiers in `design.md` Section 4 conflict with `specs/hud-and-controls/spec.md`

## 5. Final Integration & Quality Gate

- [x] **5.1 Add end-to-end headless simulation integration test and pass all factory gates**
  - Scope: `tests/integration.test.js` (new)
  - Change: Add a full-lifecycle integration test exercising Start -> Move/Rotate/Hold/HardDrop -> Line Clear Volley -> Sun Economy -> Power-Ups -> Zombie Wave Progression -> Lawnmower -> Game Over -> Restart, reconcile any deferred notes, and confirm full test suite and Vite production build pass cleanly.
  - Done when:
    - `npm test` exits 0 with all test files passing
    - `npm run build` exits 0
  - Stop and hand off if:
    - Any test suite or Vite build fails after debugging root causes

## Manual verification (operator-only, post-loop)

> Run after the loop completes and all implementer checkboxes are checked.
> `ralph-run` does NOT iterate on this section.

- [op] **Playtest game feel & 3D visual polish in desktop Chrome**
  - Launch `npm run dev` in `/home/ncheaz/Projects/pvz-tetris-3d` and open `http://127.0.0.1:5173`.
  - Play at least 2 full zombie waves, trigger a Tetris Cherry Bomb volley, use Ice-Shroom and Jalapeno power-ups, cycle all 3 camera presets (`V`), and confirm visuals feel vibrant, responsive, and fun.
