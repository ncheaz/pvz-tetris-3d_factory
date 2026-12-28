# pvz-tetris-3d — Architectural Rules

## Guiding Principles

1. **Single Owner per State & Capability:** Keep deterministic game simulation (`src/engine/`), Three.js 3D rendering (`src/scene/`), procedural Web Audio (`src/audio/`), game modes/progression (`src/modes/`), and HUD overlays (`src/ui/`) strictly separated so any agent editing one layer cannot break invariants in another.
2. **Enforce Before Documenting:** All layer boundaries and build/test checks are enforced deterministically via `.factory/guardrails.json`.
3. **Headless Verifiability & Visual Proof:** The game simulation must be 100% deterministic and unit-testable in Node (no DOM/WebGL imports in `src/engine/`), while Three.js rendering must set `preserveDrawingBuffer: true` and expose read-only telemetry on `window.__PVZ_TETRIS__` plus stable `data-testid` HUD attributes for live Chrome DevTools MCP proof.

## Enforced Module Boundaries

- **no-engine-to-scene**: Files in `src/engine/**` MUST NOT import `src/scene` (simulation stays decoupled from Three.js rendering).
- **no-engine-to-three**: Files in `src/engine/**` MUST NOT import `three` (pure Node-testable simulation).
- **no-engine-to-ui**: Files in `src/engine/**` MUST NOT import `src/ui` (DOM/HUD observes state snapshots via controller callbacks).
- **no-ui-to-three**: Files in `src/ui/**` MUST NOT import `three` directly (UI controls trigger actions through controller callbacks).

## Subsystem Contracts & Domain Invariants

- **Tetris Well (`src/engine/`):** 10 columns x 20 visible rows (+ 2 hidden spawn rows, 22 total), 7-bag randomizer mapped to 7 Plants vs. Zombies plants (`I` Peashooter, `O` Wall-Nut, `T` Sunflower, `S` Chomper, `Z` Cherry Bomb, `J` Snow Pea, `L` Torchwood), full SRS rotation with standard + I-piece wall kicks, Hold piece (1 swap per lock), Next 4-piece queue, ghost piece projection, soft/hard drop, lock delay, T-Spin / Back-to-Back / Combo / Perfect Clear scoring.
- **PvZ Lawn Defense (`src/engine/`):** 5 zombie lanes flanking the well; zombies (Basic, Conehead, Buckethead, Flag Boss) march toward the backyard porch on fixed tick intervals; line clears fire plant pea/frost/explosion volleys dealing damage & knockback and award Sun currency; players spend Sun on 3 Seed-Packet Power-Ups (`Cherry Bomb`, `Ice-Shroom`, `Jalapeno`); Lawnmowers provide a per-tier last-chance lane sweep before brains are eaten.
- **Three.js 3D Scene (`src/scene/`):** Daytime backyard checkered lawn, wooden fence, porch, recessed garden-planter 3D well, procedural canvas-textured beveled 3D plant blocks, translucent ghost piece, animated 3D marching zombies with distinct hats & HP bars, flying 3D pea/snow-pea projectiles, particle bursts, camera presets (`V`), and WebGL fallback guard if context creation fails in headless software rendering.
- **Procedural Audio (`src/audio/`):** Pure Web Audio API synthesis (zero external audio binary downloads that could 404), lazily unlocked on first user gesture, gracefully no-op in headless/Node environments, with mute toggle & volume control.
- **Modes, Atmosphere & Almanac (`src/modes/`, `src/scene/dayNightCycle.js`, `src/ui/leaderboardPanel.js`):** Adventure Waves, Zen Garden Endless, and Crazy Dave Blitz (2-min) modes; Day -> Sunset -> Foggy Night sky/lighting progression with fireflies and pumpkin lanterns; `localStorage`-persisted High Score Leaderboard and Crazy Dave's Plant & Zombie Almanac.
