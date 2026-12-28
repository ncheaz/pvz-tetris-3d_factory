# Tasks: Dynamic Day/Sunset/Night Lawn Atmosphere, Crazy Dave's Almanac, Achievements & Polish

## 1. Mode Registry, Leaderboard & Achievement Store

- [x] **1.1 Implement ModeRegistry, wave atmosphere schedule, Almanac catalogs, achievements, and LeaderboardStore**
  - Scope: `src/modes/modeRegistry.js` (new), `tests/modes-atmosphere.test.js` (new)
  - Change: Build `ATMOSPHERE_PHASES`, `getAtmospherePhaseForWave`, `PLANT_ALMANAC` (7 plants), `ZOMBIE_ALMANAC` (4 zombies), `ACHIEVEMENTS` (6 badges), and `LeaderboardStore` persisting top-10 scores per mode and unlocked achievements safely to storage.
  - Done when:
    - `npx vitest run tests/modes-atmosphere.test.js` exits 0 confirming wave-to-phase mapping (1-2 day, 3-4 sunset, 5-6 night, 7-8 day), top-10 per-mode leaderboard sorting/capping, and all 6 achievement unlock conditions
  - Stop and hand off if:
    - Any plant or zombie identifier conflicts with `src/engine/constants.js` or `src/engine/zombies.js`

## 2. Dynamic 3D Day/Sunset/Night Cycle & Camera Framing Polish

- [x] **2.1 Implement DayNightCycle 3D lighting/fireflies/pumpkins and refine classic camera framing & defender positions**
  - Scope: `src/scene/dayNightCycle.js` (new), `src/scene/lawnScene.js`, `tests/modes-atmosphere.test.js`
  - Change: Build `DayNightCycle` attaching to `scene.getAtmosphereHooks()` with smooth sky/fog/sun/hemisphere color transitions, 3D animated fireflies, and 3D glowing carved pumpkin lanterns (safe no-op in headless/2D fallback); refine `CAMERA_PRESETS.classic` (`position: [1.8, 11.6, 31.2]`, `lookAt: [1.8, 10.2, 0]`) and `DEFENDER_POSITIONS` (`x: 6.55`) in `src/scene/lawnScene.js` for unobstructed framing below the top HUD bar.
  - Done when:
    - `npx vitest run tests/modes-atmosphere.test.js tests/scene-textures.test.js` exits 0 verifying `DayNightCycle` phase transitions (`day`/`sunset`/`night`), headless fallback safety, and updated `CAMERA_PRESETS.classic` coordinates
    - `npm run build` exits 0
  - Stop and hand off if:
    - `LawnScene#getAtmosphereHooks()` does not expose `{ scene, skyColor, sunLight, hemiLight, fog, wellGroup }`

## 3. Crazy Dave's Almanac UI, REV-001 Fix & Main Extension Wiring

- [x] **3.1 Implement AlmanacModal UI, fix REV-001 keyboard mode/focus handling, and wire `@extension:modes-atmosphere` in `src/main.js`**
  - Scope: `src/ui/almanacModal.js` (new), `src/styles/almanac.css` (new), `src/ui/hud.js`, `src/ui/controls.js`, `src/main.js`, `tests/modes-atmosphere.test.js`, `tests/ui-hud.test.js`
  - Change: Build `mountAlmanacUI` rendering `[data-testid="atmosphere-badge"]`, `[data-testid="almanac-btn"]` inside `[data-testid="hud-extensions"]`, and `[data-testid="almanac-modal"]` with Plants, Zombies, and Leaderboard & Badges tabs (zero `three` imports in `src/ui/`); add `GameHud#getSelectedMode()` and fix `InputController#handleKeyDown` (`REV-001`) so `Enter` launches the selected mode and focused interactive buttons aren't hijacked; wire `DayNightCycle`, `LeaderboardStore`, and `mountAlmanacUI` cleanly in `src/main.js` at `// @extension:modes-atmosphere` and expose `atmosphere`, `almanac`, and `leaderboard` on `window.__PVZ_TETRIS__`.
  - Done when:
    - `npx vitest run tests/modes-atmosphere.test.js tests/ui-hud.test.js` exits 0 covering Almanac open/tabs/close, atmosphere badge updates, REV-001 selected-mode Enter start, and focused button non-hijacking
    - `npm test` exits 0 and `npm run build` exits 0
  - Stop and hand off if:
    - Guardrail `no-ui-to-three` flags any import inside `src/ui/`

## Manual verification (operator-only, post-loop)

> Run after the loop completes and all implementer checkboxes are checked.

- [op] **Inspect Day -> Sunset -> Night transitions & Crazy Dave's Almanac in desktop Chrome**
  - Reach Wave 3 (Sunset) and Wave 5 (Foggy Night with fireflies & glowing pumpkin lanterns), open Crazy Dave's Almanac, inspect all 3 tabs, and verify scores save to the per-mode leaderboard.
