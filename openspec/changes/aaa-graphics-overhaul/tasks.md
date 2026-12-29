# Tasks: AAA Graphics Overhaul — PvZ × Tetris Assets, Elaborate Suburban Diorama & Toned-Down Cinematic Color Grade

## 1. Unified Local Asset Loader & Toned-Down Cinematic Palettes

- [ ] **1.1 Create `src/scene/assets.js` local asset manifest/loader and update toned-down cinematic palettes**
  - Scope: `src/scene/assets.js` (new), `src/engine/constants.js`, `src/modes/modeRegistry.js`, `src/scene/textures.js`
  - Change: Define `ASSET_MANIFEST`, `getPlantAssetUrl`, `getZombieAssetUrl`, and `loadSceneAssets` loading all local `/assets/...` PBR textures and sculpted PvZ × Tetris plant tiles via `THREE.TextureLoader` (SRGB color space, RepeatWrapping for tileables, procedural grayscale bump canvas helper, zero errors in Node/headless); update plant hex colors in `src/engine/constants.js` and atmosphere phases (`day`, `sunset`, `night`, including `horizonTintHex` and `windowGlow`) in `src/modes/modeRegistry.js` plus `PLANT_ALMANAC`/`ZOMBIE_ALMANAC` `assetUrl` metadata to the toned-down natural cinematic palette in `design.md` Section 2.
  - Done when:
    - `npx vitest run tests/engine-srs.test.js tests/engine-game.test.js tests/scene-textures.test.js` exits 0
    - `node -e "import('./src/scene/assets.js').then(m => { if (!m.ASSET_MANIFEST || !m.ASSET_MANIFEST.env.suburbanHorizon) process.exit(1); })"` exits 0
  - Stop and hand off if:
    - Any file path declared in `design.md` Section 1 is missing from `public/assets/`

## 2. Elaborate 3D Suburban Backyard Diorama & Coordinated Day/Sunset/Night Grading

- [ ] **2.1 Build `src/scene/environment.js` suburban backyard diorama and wire horizon tint & glowing windows into `src/scene/dayNightCycle.js`**
  - Scope: `src/scene/environment.js` (new), `src/scene/dayNightCycle.js`
  - Change: Implement `createBackyardEnvironment({ textures, scene })` constructing the curved panoramic suburban horizon cyclorama (`suburban-horizon.jpg`), realistic mowed lawn plane (`lawn-turf.jpg` + subtle bump) with cobblestone stepping-stone path (`garden-stone.jpg`), detailed colonial house (stone foundation, clapboard siding, pitched slate roof, brick chimney, porch deck + steps + balustrade railings + striped muted awning, terracotta pots, and mullioned windows whose materials are returned in `windowMaterials`), weathered cedar picket fence (`weathered-cedar.jpg`), 3D layered oak & cypress trees, trimmed boxwood hedges & brick flowerbeds, rustic wooden garden shed with warm lantern on the right edge, galvanized watering can, and drifting sunlit pollen motes; update `DayNightCycle` to smoothly tint `horizonMaterial.color` and animate `windowMaterials` warm emissive glow across Day -> Sunset -> Foggy Night while staying null-safe in headless/fallback mode.
  - Done when:
    - `npx vitest run tests/modes-atmosphere.test.js` exits 0
    - `npm run build` exits 0
  - Stop and hand off if:
    - `DayNightCycle` public API (`update`, `setPhase`, `getState`, `dispose`) breaks compatibility with `src/main.js`

## 3. Sculpted Beveled 3D Plant Blocks, Ornate Planter Well & PBR IBL Lighting

- [ ] **3.1 Upgrade `src/scene/entities.js` and `src/scene/lawnScene.js` to RoundedBoxGeometry PBR blocks, ornate planter well, RoomEnvironment IBL, and toned-down 3D characters**
  - Scope: `src/scene/entities.js`, `src/scene/lawnScene.js`, `src/scene/particles.js`
  - Change: Replace flat box blocks with `RoundedBoxGeometry` (`three/examples/jsm/geometries/RoundedBoxGeometry.js`) + `MeshPhysicalMaterial` (`clearcoat`, `bumpMap`, real loaded PvZ × Tetris plant tile maps, removing the flat floating sticker plane); rebuild the garden planter well with mossy limestone plinth (`garden-stone.jpg`), damp potting-soil backplate (`potting-soil.jpg`), weathered cedar beams (`weathered-cedar.jpg`), wrought-iron corner brackets, and 3D trailing ivy vines; integrate `createBackyardEnvironment`, `PMREMGenerator` + `RoomEnvironment` IBL (`scene.environment`, `environmentIntensity: 0.42`), three-point lighting with subtle cool rim light, `toneMappingExposure = 0.96`, toned-down realistic 3D Peashooter/Sunflower/Lawnmower/Zombie materials (including necktie + IBL metallic bucket), expose `horizonMaterial` & `windowMaterials` in `getAtmosphereHooks()`, and report `environmentEnabled`, `loadedAssetsCount`, `totalAssetsCount`, and `graphicsProfile: 'aaa-pbr'` in `getRendererInfo()`.
  - Done when:
    - `npx vitest run tests/scene-textures.test.js tests/modes-atmosphere.test.js` exits 0
    - `npm run build` exits 0
  - Stop and hand off if:
    - `RoundedBoxGeometry` or `RoomEnvironment` cannot be imported from `three/examples/jsm/`

## 4. Toned-Down Heirloom HUD Styling & Real PvZ Artwork Integration

- [ ] **4.1 Refine HUD & Almanac CSS to toned-down antique walnut/parchment and render real local PvZ plant & zombie images**
  - Scope: `src/ui/hud.js`, `src/ui/almanacModal.js`, `src/styles/main.css`, `src/styles/almanac.css`, `src/styles/audio.css`
  - Change: Replace overly saturated neon green/cyan/yellow CSS tokens with warm heirloom parchment, antique walnut wood, muted botanical sage, and brushed brass borders; render real local `<img src="/assets/plants/...">` icons inside the 3 Seed-Packet Power-Up cards (`cherrybomb.jpg`, `ice-shroom.jpg`, `jalapeno.jpg`), Plant Guide thumbnails, Start Screen crest medallion row, and Crazy Dave's Almanac Plants tab, plus `/assets/sprites/zombie-emblem.jpg` on the Zombies tab, preserving every existing `data-testid` selector and importing zero `three` symbols inside `src/ui/**`.
  - Done when:
    - `npx vitest run tests/ui-hud.test.js tests/modes-atmosphere.test.js` exits 0
    - `npm run build` exits 0
  - Stop and hand off if:
    - Guardrail `no-ui-to-three` flags any import in `src/ui/**`

## 5. Final AAA Graphics Verification Tests & Full Factory Gate

- [ ] **5.1 Add `tests/aaa-graphics.test.js` and verify full test suite, build, and guardrails**
  - Scope: `tests/aaa-graphics.test.js` (new), `tests/scene-textures.test.js`, `tests/modes-atmosphere.test.js`, `tests/ui-hud.test.js`
  - Change: Add dedicated unit/DOM tests covering `ASSET_MANIFEST` completeness (all files exist in `public/assets/`), `loadSceneAssets` headless safety, toned-down saturation bounds on plant/atmosphere palettes, `createBackyardEnvironment` structure (`horizonMesh`, `windowMaterials`, trees, shed, pollen), `DayNightCycle` horizon tint & window glow progression, `LawnScene#getRendererInfo()` AAA telemetry (`graphicsProfile: 'aaa-pbr'`), and real `<img>` asset rendering inside HUD Seed Packets and Crazy Dave's Almanac; reconcile any outdated test expectations and pass all gates.
  - Done when:
    - `npm test` exits 0 with all test files passing
    - `npm run build` exits 0
  - Stop and hand off if:
    - Any unit test, integration test, or Vite build fails after debugging root causes

## Manual verification (operator-only, post-loop)

> Run after the loop completes and all implementer checkboxes are checked.

- [op] **Visual art direction review in desktop Chrome**
  - Open `http://127.0.0.1:5173`, inspect the sculpted ceramic PvZ × Tetris blocks, curved panoramic neighborhood horizon, colonial house with chimney & glowing night windows, oak trees, garden shed, cobblestone path, and toned-down parchment HUD across Day, Sunset, and Night waves.
