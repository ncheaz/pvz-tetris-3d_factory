# Specification: AAA Graphics, PvZ × Tetris Assets, Elaborate Backyard Diorama & Toned-Down Color Grade

## ADDED Requirements

### Requirement: Local High-Resolution PvZ × Tetris Visual Asset Pack and Safe Loader
The scene asset layer (`src/scene/assets.js`) MUST define `ASSET_MANIFEST` pointing strictly to local static files under `/assets/` (`suburban-horizon.jpg`, `lawn-turf.jpg`, `potting-soil.jpg`, `weathered-cedar.jpg`, `garden-stone.jpg`, all 7 plant tetromino tiles, `ice-shroom.jpg`, `jalapeno.jpg`, and `zombie-emblem.jpg`), load textures via `THREE.TextureLoader` with `THREE.SRGBColorSpace` in browsers, degrade cleanly in headless Node/Vitest environments, and report `loadedAssetsCount` and `totalAssetsCount` through `LawnScene#getRendererInfo()`.

#### Scenario: Live browser loads all local PvZ × Tetris visual assets with HTTP 200 and zero network errors
- **GIVEN** the game is served from the Vite dev or preview server and opened in Chrome
- **WHEN** the Three.js scene and HUD initialize
- **THEN** every requested `/assets/...` texture and portrait image MUST return HTTP 200 with zero 4xx/5xx network errors
- **AND** `window.__PVZ_TETRIS__.getRendererInfo().loadedAssetsCount` MUST be greater than 0 and `graphicsProfile` MUST equal `'aaa-pbr'`

### Requirement: Sculpted Beveled 3D Tetris Plant Blocks and Physically-Based IBL Lighting
The renderer (`src/scene/lawnScene.js`, `src/scene/entities.js`) MUST render Tetris plant blocks using chamfered `RoundedBoxGeometry` and `MeshPhysicalMaterial` mapped with the sculpted PvZ × Tetris tile textures and bump relief, enable `PMREMGenerator` + `RoomEnvironment` Image-Based Lighting (`environmentEnabled === true`), and seat blocks inside an ornate mossy-stone and weathered-cedar garden planter with recessed potting-soil backdrop, wrought-iron corner brackets, and trailing 3D ivy vines.

#### Scenario: WebGL scene enables PMREM environment lighting and renders beveled physical plant blocks
- **GIVEN** a live WebGL session in Chrome
- **WHEN** gameplay starts and an active piece descends inside the well
- **THEN** `window.__PVZ_TETRIS__.getRendererInfo().environmentEnabled` MUST be `true`
- **AND** the well backplate, cedar planter rails, stone plinth, and beveled 3D plant blocks MUST render cleanly with zero WebGL console errors

### Requirement: Elaborate Realistic Suburban Backyard Diorama and Coordinated Day/Sunset/Night Grading
The environment layer (`src/scene/environment.js`, `src/scene/dayNightCycle.js`) MUST construct a multi-layered 3D suburban backyard background including a curved panoramic neighborhood horizon cyclorama (`suburban-horizon.jpg`), a detailed colonial house (pitched roof, brick chimney, stone foundation, porch railings, striped awning, mullioned windows that glow warmly at Sunset and Night), 3D layered oak/cypress trees, boxwood hedges, cobblestone stepping-stone path, rustic backyard garden shed, terracotta pots, and drifting sunlit pollen motes, all rendered in a toned-down natural filmic color palette across Day, Sunset, and Night phases.

#### Scenario: Advancing waves smoothly grades the panoramic horizon and lights house windows at Sunset and Night
- **GIVEN** a live game running on Wave 1 (`day`)
- **WHEN** the atmosphere updates to Wave 3 (`sunset`) and Wave 5 (`night`)
- **THEN** the curved horizon tint MUST darken smoothly from daylight to twilight and night
- **AND** house and garden-shed window emissive glow MUST increase during Sunset and Night while keeping zero console errors

### Requirement: Toned-Down Heirloom HUD Styling and Real PvZ Artwork in Seed Packets & Almanac
The UI layer (`src/ui/hud.js`, `src/ui/almanacModal.js`, `src/styles/*.css`) MUST use toned-down antique-walnut, heirloom-parchment, and muted botanical tones (zero neon lime/cyan washes), display the real local PvZ plant tile images (`<img src="/assets/plants/...">`) inside the 3 top Seed-Packet Power-Up buttons, Plant Guide legend, Start Screen crest, and Crazy Dave's Almanac cards, while preserving all existing `data-testid` hooks and importing zero `three` symbols in `src/ui/**`.

#### Scenario: Seed-Packet power-ups and Crazy Dave's Almanac render real loaded local plant artwork
- **GIVEN** the game is running in Chrome
- **WHEN** inspecting `[data-testid="powerup-cherry"]`, `[data-testid="powerup-ice"]`, `[data-testid="powerup-jalapeno"]`, and opening `[data-testid="almanac-modal"]`
- **THEN** each power-up card and each plant card in the Almanac MUST contain a loaded `<img>` element (`complete === true && naturalWidth > 0`) pointing to `/assets/plants/...`
- **AND** the Zombies tab in the Almanac MUST render `/assets/sprites/zombie-emblem.jpg` cleanly
