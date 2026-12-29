# Specification: Three.js 3D Lawn Scene

## ADDED Requirements

### Requirement: 3D Backyard Lawn, Textured Plant Blocks, Animated Zombies, and VFX
The scene layer (`src/scene/`) MUST render a 3D Three.js backyard lawn environment containing a recessed 10x20 garden-planter Tetris well, procedurally canvas-textured 3D plant blocks for all 7 tetromino types, a translucent 3D ghost piece, animated 3D marching zombies on 5 lawn lanes, perched 3D Peashooter defenders, 3D lawnmowers, flying pea/frost projectiles, and particle bursts.

#### Scenario: Three.js WebGL canvas mounts cleanly with preserveDrawingBuffer and zero errors
- **GIVEN** the application is loaded at `/` in Chrome
- **WHEN** the scene initializes inside `#canvas-container`
- **THEN** a `<canvas>` element with non-zero width and height MUST be mounted
- **AND** `window.__PVZ_TETRIS__.getRendererInfo()` MUST report a valid renderer mode (`'webgl'` or `'fallback-2d'`) with zero uncaught console errors

### Requirement: Switchable 3D Camera Presets
The scene MUST support three distinct camera presets (`classic`, `isometric`, `dramatic`) switchable via the `V` key or the HUD camera button without interrupting gameplay.

#### Scenario: Cycling camera preset updates the active 3D camera viewpoint
- **GIVEN** an active game running in the `'classic'` camera preset
- **WHEN** the user clicks `[data-testid="camera-btn"]` or presses `V`
- **THEN** the camera preset MUST advance to `'isometric'` and `window.__PVZ_TETRIS__.getRendererInfo().cameraPreset` MUST equal `'isometric'`
