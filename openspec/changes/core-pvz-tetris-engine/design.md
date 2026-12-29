# Design: Core PvZ 3D Tetris Engine, Scene & HUD

## 1. Architecture & Layer Boundaries

All code resides in `/home/ncheaz/Projects/pvz-tetris-3d/src/`:

```text
src/
├── engine/               # Pure deterministic simulation (ZERO DOM, ZERO Three.js)
│   ├── constants.js      # Board dims, plant metadata, scoring, power-up costs, timing
│   ├── tetrominoes.js    # 7 plant shapes x 4 rotation states + seeded 7-bag generator
│   ├── srs.js            # SRS wall-kick tables (JLSTZ & I) + T-Spin corner classifier
│   ├── zombies.js        # Zombie archetypes, 5-lane wave spawning, combat & lawnmowers
│   └── gameEngine.js     # Complete state machine, tick(), actions, snapshots, event bus
├── scene/                # Three.js 3D backyard lawn & garden-planter well renderer
│   ├── textures.js       # Procedural CanvasTexture generators for 7 plants, grass, wood
│   ├── entities.js       # 3D meshes: planter well, plant defenders, zombies, lawnmowers, projectiles
│   ├── particles.js      # 3D bursts: sun orbs, leaves/soil, fireballs, frost flakes, shockwaves
│   └── lawnScene.js      # Scene, lighting, camera presets, resize, render(snapshot, dt), fallback
├── ui/                   # Decoupled DOM HUD & keyboard/pointer controller (ZERO Three.js)
│   ├── hud.js            # Start screen, top seed-bank bar, sidebars, previews, pause/gameover modals
│   └── controls.js       # Keyboard DAS/ARR handler + button/pointer bindings
├── styles/
│   └── main.css          # Polished PvZ wooden-frame, garden-parchment, seed-packet styling
└── main.js               # Wires GameEngine + LawnScene + GameHud + InputController + extension hooks
```

## 2. Deterministic Game Rules & Contracts

### 2.1 Board & Coordinates
- Visible well: `COLS = 10`, `VISIBLE_ROWS = 20`, hidden spawn buffer: `BUFFER_ROWS = 2`, `TOTAL_ROWS = 22`.
- Row `0` is the **top** of the buffer; rows `2..21` are visible (`21` is the bottom floor).
- Cells store `null` (empty) or `{ type: 'I'|'O'|'T'|'S'|'Z'|'J'|'L', plantId: string }`.

### 2.2 Seven PvZ Plant Tetrominoes
| Piece | Plant Name | Hex Color | Accent | Special Trait |
| :--- | :--- | :--- | :--- | :--- |
| `I` | Peashooter Vine | `#43c647` | `#1b6e22` | Classic long defender; fires emerald peas |
| `O` | Wall-Nut Fortress | `#b87b42` | `#6e411a` | Sturdy armored shell; solid lawn anchor |
| `T` | Sunflower | `#ffd53d` | `#b87600` | +10 bonus Sun whenever a Sunflower block is part of a cleared line |
| `S` | Chomper | `#8e44ad` | `#4a146b` | High-bite plant; extra combo impact |
| `Z` | Cherry Bomb | `#e53935` | `#7f0000` | Explosive crimson blocks; fiery sparks on clear |
| `J` | Snow Pea | `#29b6f6` | `#01579b` | Icy cyan blocks; chills leading zombie on clear |
| `L` | Torchwood | `#fb8c00` | `#9c3c00` | Flaming orange timber; scorches armor |

### 2.3 SRS Rotation, Wall Kicks & T-Spin Detection
- Rotation states `0` (spawn), `1` (R / 90° CW), `2` (2 / 180°), `3` (L / 270° CW).
- Spawn position: `x = 3`, `y = 0` (for all 4x4/3x3 bounding boxes so pieces enter in buffer rows `0..2`).
- Standard SRS offset kick tables for `J, L, S, T, Z` and dedicated SRS kick table for `I`; `O` returns `[[0, 0]]`.
- Note on Y-axis convention: Standard SRS kick table `+y` means **upward**, which maps to **`dy = -kickY`** in our top-down row index (`row 21` = bottom). Every wall kick test MUST apply `nx = x + kickX`, `ny = y - kickY`.
- T-Spin classifier on lock when `active.type === 'T'` and last successful action was `'rotate'`: count occupied or out-of-bounds diagonal corners around the T center `(x + 1, y + 1)`. `>= 3` occupied corners = `'full'` T-Spin (or `'mini'` if front-two corners only have 1 occupied and kick index `< 4`).

### 2.4 Scoring, Gravity & Lock Delay
- Level starts at `1`, increases every `10` cleared lines (`level = Math.floor(lines / 10) + 1`).
- Drop interval in ms: `Math.max(80, Math.round(1000 * Math.pow(0.84, level - 1)))`.
- Lock delay: `500` ms once resting on ground, reset on successful horizontal move or rotation up to `15` resets per piece.
- Base line-clear points (multiplied by `level`):
  - Single: `100`, Double: `300`, Triple: `500`, Tetris: `800`
  - T-Spin Mini Single: `200`, T-Spin Single: `800`, T-Spin Double: `1200`, T-Spin Triple: `1600`
  - Back-to-Back (consecutive Tetris or T-Spin clears): `1.5x` multiplier
  - Combo: `+50 * combo * level` for `combo >= 1`
  - Perfect Clear (board completely empty after clear): `+2000 * level`
  - Soft drop: `+1` per row; Hard drop: `+2` per row.

### 2.5 PvZ Zombie Waves, Sun Currency & Power-Ups
- **Modes supported in core engine**: `'adventure'` (default, active zombies + waves), `'zen'` (relaxing endless, zombies stay gentle / non-lethal), `'blitz'` (120-second score attack with rapid waves).
- **Sun Economy**:
  - Start with `50` Sun (capped at `999`).
  - Passive sky-sun drop awards `+25` Sun every `12` seconds while playing.
  - Line clear awards Sun: Single `+15`, Double `+35`, Triple `+60`, Tetris `+100`, plus `+10` per Sunflower (`T`) block in cleared rows (capped at `+40` bonus per clear).
- **Zombie Archetypes** (5 lanes `0..4`, marching from `x = 1.0` far right edge toward `x = 0.0` porch):
  - `basic`: HP `30`, speed `0.022`/sec, score `100`
  - `conehead`: HP `65`, speed `0.020`/sec, score `200`
  - `buckethead`: HP `110`, speed `0.017`/sec, score `350`
  - `flag`: HP `90`, speed `0.026`/sec, score `300` (announces new wave!)
- **Line Clear Volley Damage**:
  - Single: `35` dmg to nearest zombie + knockback `0.10`
  - Double: `55` dmg to up to 2 nearest zombies + knockback `0.15`
  - Triple: `85` dmg to up to 3 nearest zombies + knockback `0.22`
  - Tetris (4 lines): `160` dmg MEGA CHERRY BLAST to ALL zombies + knockback `0.35`
  - T-Spin bonus: chills ALL zombies (`chillTimer = 5000` ms, halving speed) + `+40` bonus frost damage.
- **Seed-Packet Power-Ups** (deduct Sun if affordable, emit `powerUpUsed`):
  1. `cherryBomb` (`cost: 75`): Clears the bottom 2 non-empty rows of the well (awarding `400 * level` points), deals `150` dmg to all zombies, triggers explosion VFX.
  2. `iceShroom` (`cost: 50`): Freezes gravity AND zombie march for `6000` ms (`freezeTimer = 6000`) and chills all zombies.
  3. `jalapeno` (`cost: 60`): Incinerates the highest occupied row cleanly (shifting blocks down, awarding `250 * level` points) and deals `120` dmg to the closest zombie's entire lane.
- **Lawnmowers**:
  - Start with `2` lawnmowers. If any zombie reaches `x <= 0` in `'adventure'` or `'blitz'`:
    - If `lawnmowers > 0`: decrement `lawnmowers`, sweep/destroy ALL zombies currently at `x < 0.45`, knock remaining zombies back `+0.25`, emit `lawnmowerTriggered` event!
    - Else (`lawnmowers === 0`): set `status = 'gameover'`, `gameOverReason = 'zombies'`, emit `gameOver`.
  - If a newly spawned piece immediately collides on the well: set `status = 'gameover'`, `gameOverReason = 'topout'`, emit `gameOver`.

### 2.6 Engine Public API & Event Bus
- `new GameEngine({ mode = 'adventure', seed = Date.now() })`
- Methods: `start(mode)`, `pause()`, `resume()`, `togglePause()`, `restart()`, `moveLeft()`, `moveRight()`, `softDrop()`, `hardDrop()`, `rotateCW()`, `rotateCCW()`, `hold()`, `usePowerUp(id)`, `tick(dtMs)`, `getSnapshot()`, `on(event, listener)` (returns unsubscribe fn), `addSun(amount)` (helper for sky sun click).
- `getSnapshot()` returns a plain serializable object with: `status`, `mode`, `board`, `active`, `ghostY`, `hold`, `holdLocked`, `nextQueue`, `score`, `highScore`, `level`, `lines`, `combo`, `backToBack`, `sun`, `wave`, `waveProgress`, `zombies`, `lawnmowers`, `freezeTimer`, `timeRemainingMs`, `lastActionBanner`, `gameOverReason`, `stats` (`tetrises`, `tSpins`, `zombiesDefeated`, `powerUpsUsed`, `maxCombo`).

## 3. Three.js 3D Scene Design (`src/scene/`)

- **Renderer**: `THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true })`, `pixelRatio = Math.min(window.devicePixelRatio || 1, 2)`, `shadowMap.enabled = true`, `shadowMap.type = THREE.PCFSoftShadowMap`, tone mapping `ACESFilmicToneMapping`.
- **Safe Fallback**: Wrap WebGLRenderer construction in `try/catch`; if WebGL cannot initialize (e.g., restricted headless GPU), gracefully create a crisp 2D `<canvas data-renderer="fallback-2d">` renderer so the page NEVER throws uncaught console errors!
- **World Layout (Right-Handed Y-Up)**:
  - Tetris well centered at `x = -4.5 .. +4.5` (width `10` units), `y = 0 .. 20` (height `20` units), `z = 0`.
  - Backyard Lawn plane spans `x = -24 .. +28`, `z = -18 .. +22`, `y = -0.6` with checkered bright/dark lush grass `CanvasTexture`.
  - Left side (`x = -13 .. -6`): Cozy wooden house porch deck, white clapboard house facade, red-and-white striped awning, welcome mat, and 2 bright red 3D Lawnmowers ready beside the garden edge!
  - Behind well (`z = -4.5`): Rustic cedar picket backyard fence, puffy white stylized 3D clouds drifting gently across a vivid blue sky (`#74c7f7`), warm glowing 3D Sun sphere in upper right sky.
  - Right side (`x = +7 .. +20`, 5 lanes across `z = -4 .. +4`): Dedicated PvZ Zombie Approach Lawn! Animated 3D zombies march leftwards from `x = +19` toward the garden rim (`x = +6.5`), with swinging arms, bobbing walk cycle, traffic cone (`conehead`), silver bucket (`buckethead`), red waving flag (`flag`), frosty cyan emissive tint when chilled, and floating HP bars!
  - Garden Rim Defenders (`x = +5.8`, along `z = -3, 0, +3`): 3 stylized 3D Peashooter & Sunflower models bobbing cheerfully and recoiling when firing glowing 3D emerald peas / icy snow peas toward the zombies!
- **3D Plant Blocks**:
  - Rounded/beveled `BoxGeometry(0.92, 0.92, 0.92)` (or beveled extruded/chamfered look with inner specular face) using procedural `CanvasTexture` per plant type so every Tetromino is instantly recognizable by both silhouette color AND iconic PvZ motif!
  - Translucent wireframe/glowing 3D Ghost Piece at `(active.x, ghostY)` so landing alignment is effortless.
- **Camera Presets (`setCameraPreset(name)` / `cycleCameraPreset()`)**:
  - `'classic'`: position `(1.5, 11.2, 26.5)`, lookAt `(1.5, 9.8, 0)` — crisp front-3D view showing both the full 10x20 Tetris well AND the marching zombies on the right lawn!
  - `'isometric'`: position `(-7.5, 16.5, 24.5)`, lookAt `(1.8, 9.2, 0)` — angled diorama perspective showcasing 3D depth!
  - `'dramatic'`: position `(2.2, 7.2, 25.0)`, lookAt `(1.5, 10.6, 0)` — heroic low-angle lawn perspective!
- **Extension Support**: Expose `scene.getAtmosphereHooks()` returning `{ scene, skyColor, sunLight, hemiLight, fog, wellGroup }` so `almanac-modes-and-atmosphere` can cleanly layer Day/Sunset/Night lighting, fireflies, and glowing pumpkin lanterns in Wave 2 without modifying core scene logic!

## 4. HUD, Controls & Verification Contract (`src/ui/`, `src/main.js`)

- **Stable `data-testid` selectors**:
  - `start-screen`, `mode-adventure`, `mode-zen`, `mode-blitz`, `start-game-btn`
  - `gameplay-hud`, `sun-count`, `powerup-cherry`, `powerup-ice`, `powerup-jalapeno`
  - `score-value`, `highscore-value`, `level-value`, `lines-value`, `wave-value`, `lawnmowers-value`, `zombie-count`
  - `hold-preview`, `next-preview`, `action-banner`, `wave-progress`
  - `camera-btn`, `pause-btn`, `hud-extensions`
  - `pause-overlay`, `resume-btn`, `pause-restart-btn`
  - `gameover-overlay`, `gameover-title`, `restart-btn`
- **Global Inspection Hook (`window.__PVZ_TETRIS__`)**:
  - `getSnapshot()`: current engine snapshot
  - `getRendererInfo()`: `{ mode: 'webgl' | 'fallback-2d', cameraPreset, canvasWidth, canvasHeight }`
  - `engine`: engine instance (for deterministic verification probes & Wave 2 extension wiring)
  - `scene`: lawn scene instance
  - `hud`: HUD instance
- **High Score Persistence**: Read/write `localStorage` key `'pvz-tetris-3d:highscore'` wrapped safely for non-browser/restricted storage contexts.
