# Proposal: Core Plants vs. Zombies 3D Tetris Engine & Lawn Experience

## Summary

Build the core **Lawnfall: Plants vs. Zombies 3D Tetris** browser game in Three.js with a clean separation between headless game simulation (`src/engine/`), 3D backyard lawn rendering (`src/scene/`), and PvZ Seed-Packet HUD & controls (`src/ui/`).

Every standard Tetris mechanic (10x20 well, 7-bag randomizer, SRS rotation + wall kicks, Hold piece, Next 4 queue, ghost landing projection, lock delay, hard/soft drop, T-Spin / Back-to-Back / Combo / Perfect Clear scoring) is tightly unified with a Plants vs. Zombies backyard defense gameplay loop:

- **7 Iconic PvZ Plant Tetrominoes**: Peashooter (`I`), Wall-Nut (`O`), Sunflower (`T`), Chomper (`S`), Cherry Bomb (`Z`), Snow Pea (`J`), and Torchwood (`L`).
- **Marching Zombie Waves**: Basic, Conehead, Buckethead, and Flag Boss zombies march across 5 lawn lanes beside the 3D garden-planter Tetris well.
- **Line-Clear Plant Volleys & Sun Economy**: Clearing lines fires animated 3D pea/snow-pea/explosive volleys that damage and knock back zombies while generating **Sun** currency.
- **3 Active PvZ Seed-Packet Power-Ups**: **Cherry Bomb** (`1`, 75 Sun), **Ice-Shroom Freeze** (`2`, 50 Sun), and **Jalapeno Row Clear** (`3`, 60 Sun).
- **Last-Chance Lawnmowers**: Two backyard lawnmowers defend the porch before a zombie breach triggers `"THE ZOMBIES ATE YOUR BRAINS!"`.

## Scope

- `src/engine/constants.js`, `src/engine/tetrominoes.js`, `src/engine/srs.js`, `src/engine/zombies.js`, `src/engine/gameEngine.js`
- `src/scene/textures.js`, `src/scene/entities.js`, `src/scene/particles.js`, `src/scene/lawnScene.js`
- `src/ui/hud.js`, `src/ui/controls.js`, `src/styles/main.css`, `src/main.js`
- Unit and integration tests under `tests/`

## Non-Goals (Handled by Separate Parallel OpenSpec Changes)

- Procedural Web Audio API sound effects and whimsical lawn BGM loop (scoped to `synth-audio-and-juice`).
- Dynamic Day/Sunset/Night 3D atmosphere lighting, Crazy Dave's Almanac, Achievements, and Leaderboard modal (scoped to `almanac-modes-and-atmosphere`).
- Multiplayer networking or backend persistence.

## Rollout Boundaries & Extension Hooks

- `src/main.js` MUST include cleanly demarcated extension hooks (`// @extension:audio` and `// @extension:modes-atmosphere`) and expose the engine event emitter, scene instance, and HUD top-bar extension slot (`data-testid="hud-extensions"`) so parallel follow-up OpenSpec branches merge with zero conflicts.
- `src/engine/**` MUST remain 100% pure JavaScript with zero imports of `three`, `src/scene`, or `src/ui` (enforced by `.factory/guardrails.json`).
- `src/ui/**` MUST NOT import `three` directly (enforced by `.factory/guardrails.json`).

## Impacted Feature Map Entries

- Creates/updates `.factory/feature-map/pvz-tetris-gameplay.md` (verified live via Chrome DevTools MCP on `http://127.0.0.1:<PORT>/`).
