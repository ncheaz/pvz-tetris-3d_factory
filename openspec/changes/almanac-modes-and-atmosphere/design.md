# Design: Dynamic Lawn Atmosphere, Crazy Dave's Almanac, Leaderboard & Wave 1 Polish

## 1. Mode Registry, Leaderboard & Achievements (`src/modes/modeRegistry.js`)

Pure JavaScript module (zero Three.js, zero DOM dependencies):
- `ATMOSPHERE_PHASES`:
  - `'day'` (Waves 1-2, 7-8, ...): `{ id: 'day', label: 'DAY', icon: '☀️', skyHex: 0x74c7f7, fogHex: 0x8fd6ff, fogNear: 44, fogFar: 95, sunHex: 0xfff5d6, sunIntensity: 1.35, hemiSkyHex: 0xcbeeff, hemiGroundHex: 0x3b7a2a, hemiIntensity: 0.78, nightFactor: 0 }`
  - `'sunset'` (Waves 3-4, 9-10, ...): `{ id: 'sunset', label: 'SUNSET', icon: '🌅', skyHex: 0xf48c52, fogHex: 0xe67e4d, fogNear: 38, fogFar: 86, sunHex: 0xffb36b, sunIntensity: 1.05, hemiSkyHex: 0xffc699, hemiGroundHex: 0x422e22, hemiIntensity: 0.62, nightFactor: 0.45 }`
  - `'night'` (Waves 5-6, 11-12, ...): `{ id: 'night', label: 'NIGHT', icon: '🌙', skyHex: 0x162244, fogHex: 0x1d2b4f, fogNear: 28, fogFar: 74, sunHex: 0x9bb8ff, sunIntensity: 0.58, hemiSkyHex: 0x4b6399, hemiGroundHex: 0x14261c, hemiIntensity: 0.48, nightFactor: 1.0 }`
- `getAtmospherePhaseForWave(wave)`: `const bucket = Math.floor((Math.max(1, wave) - 1) / 2) % 3; return ['day', 'sunset', 'night'][bucket];`
- `PLANT_ALMANAC`: All 7 PvZ tetrominoes (`I`, `O`, `T`, `S`, `Z`, `J`, `L`) with `type`, `name`, `color`, `ability`, and Crazy Dave flavor quip.
- `ZOMBIE_ALMANAC`: All 4 zombie archetypes (`basic`, `conehead`, `buckethead`, `flag`) with `id`, `name`, `hp`, `speedLabel`, and tactical counter tip.
- `ACHIEVEMENTS` (6 badges):
  1. `first-tetris`: Clear a 4-line Tetris (`stats.tetrises >= 1`)
  2. `tspin-botanist`: Execute a T-Spin (`stats.tSpins >= 1`)
  3. `power-gardener`: Trigger any PvZ Seed-Packet power-up (`stats.powerUpsUsed >= 1`)
  4. `zombie-slayer`: Defeat 5+ zombies in a single run (`stats.zombiesDefeated >= 5`)
  5. `sunset-survivor`: Reach Wave 3 Sunset (`wave >= 3`)
  6. `night-watch`: Reach Wave 5 Foggy Night (`wave >= 5`)
- `LeaderboardStore({ storage, leaderboardKey = 'pvz-tetris-3d:leaderboard', achievementsKey = 'pvz-tetris-3d:achievements' })`:
  - `recordRun({ mode, score, wave, lines, date })`: stores top 10 descending by `score` per mode (`adventure`, `zen`, `blitz`), ignores `score <= 0`.
  - `getTopScores(mode)`: returns sorted array (max 10).
  - `evaluateAchievements(snapshot)`: unlocks newly earned achievement IDs, persists them, and returns `{ unlockedIds, newlyUnlocked }`.

## 2. Dynamic 3D Day/Sunset/Night Cycle (`src/scene/dayNightCycle.js`)

`DayNightCycle({ atmosphereHooks })`:
- Accepts the object returned by `scene.getAtmosphereHooks()` (`{ scene, skyColor, sunLight, hemiLight, fog, wellGroup }`).
- If `atmosphereHooks.scene` is null (2D fallback / headless Node), still tracks `currentPhase` and `targetPhase` cleanly without throwing!
- When `atmosphereHooks.scene` is a live `THREE.Scene`:
  - Creates a `nightPropsGroup` added to `scene`:
    - **2 Carved Glowing 3D Jack-o'-Lantern Pumpkins** flanking the bottom rim of the planter well (`x = -5.8, z = 1.4` and `x = 5.6, z = 2.6`) with warm orange emissive faces + subtle `THREE.PointLight`s whose intensity scales smoothly with `nightFactor`.
    - **28 Animated Glowing 3D Fireflies** (`THREE.Points` or tiny glowing spheres drifting gently over the backyard lawn) whose opacity/scale fades in during Sunset & Night (`nightFactor > 0.15`).
  - `update(wave, dtMs)` (or `setPhase(phaseId)`): smoothly lerps `scene.background`, `scene.fog.color`, `scene.fog.near/far`, `sunLight.color/intensity`, `hemiLight.color/groundColor/intensity`, pumpkin lantern flicker, and firefly float motion!
  - `getState()` -> `{ phase: 'day'|'sunset'|'night', label, icon, nightFactor }`.
  - `dispose()`: cleanly removes `nightPropsGroup` and disposes geometries/materials.

## 3. Crazy Dave's Almanac & Leaderboard Modal (`src/ui/almanacModal.js` + `src/styles/almanac.css`)

- Zero imports of `three` (enforced by `no-ui-to-three` guardrail!).
- `mountAlmanacUI({ mountEl, overlayRoot, leaderboardStore, onOpen, onClose })`:
  - Imports `'../styles/almanac.css'`.
  - Mounts inside `mountEl` (`[data-testid="hud-extensions"]`):
    - Live atmosphere pill (`data-testid="atmosphere-badge"`, shows `☀️ DAY` / `🌅 SUNSET` / `🌙 NIGHT`).
    - Compact button (`data-testid="almanac-btn"`, label `📖 Almanac`).
  - Mounts modal overlay (`data-testid="almanac-modal"`, hidden by default) inside `overlayRoot` (`#hud-root`):
    - Header: `"CRAZY DAVE'S ALMANAC"` + close button (`data-testid="almanac-close-btn"`).
    - 3 tab buttons:
      - `data-testid="almanac-tab-plants"` (default active) — 7 color-swatched plant cards with special abilities & Crazy Dave tips.
      - `data-testid="almanac-tab-zombies"` — 4 zombie cards with HP, speed, and counter tactics.
      - `data-testid="almanac-tab-leaderboard"` — Per-mode Top-10 scores table + 6 Achievement badges (showing unlocked vs locked status).
  - Opening the Almanac calls `onOpen()` (which pauses gameplay if currently playing); closing calls `onClose()` (resuming if it paused gameplay).
  - Exposes `{ open(tab), close(), isOpen(), setAtmosphere(phaseInfo), refresh(), dispose() }`.

## 4. Wave 1 Visual Framing & Reviewer (`REV-001`) Polish

- **`src/scene/lawnScene.js`**:
  - Update `CAMERA_PRESETS.classic` from `position: [1.5, 11.2, 26.5], lookAt: [1.5, 9.8, 0]` to `position: [1.8, 11.6, 31.2], lookAt: [1.8, 10.2, 0]` so the entire 10x20 wooden planter well rim clears the top Seed-Bank HUD bar with comfortable breathing room.
  - Shift `DEFENDER_POSITIONS` from `x: 5.85` to `x: 6.55` so both Peashooters and the Sunflower defender sit cleanly outside the right wooden planter rail without clipping.
- **`src/ui/hud.js` & `src/ui/controls.js` (Fixing Reviewer Finding `REV-001`)**:
  - Add `getSelectedMode()` on `GameHud` returning `this.selectedMode`.
  - In `InputController.handleKeyDown(event)`:
    - Check if `event.target` is an interactive element (`BUTTON`, `A`, `INPUT`, `SELECT`, `TEXTAREA`) when `status !== 'playing'`; if so, return `false` so native Enter/Space button activation is never hijacked!
    - When `code === 'Enter' && status === 'idle'` (and target is not a focused button), invoke `this.handlers.onStart?.()` with no hardcoded mode override so `main.js` uses `hud.getSelectedMode()`.
  - In `src/main.js`, wire `startGame = (mode) => { engine.start(mode || hud.getSelectedMode()); ... }`.

## 5. `src/main.js` Extension Wiring (`// @extension:modes-atmosphere`)

- Wire ONLY inside the `// @extension:modes-atmosphere` block (plus minimal import at top, frame-loop atmosphere update, game-over leaderboard/achievement recording, and `window.__PVZ_TETRIS__.atmosphere` & `window.__PVZ_TETRIS__.almanac` exposure). Do NOT modify the `// @extension:audio` comment block so `synth-audio-and-juice` merges cleanly!
