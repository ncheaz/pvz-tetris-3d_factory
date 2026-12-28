# pvz-tetris-3d — Feature Map

The Feature Map is the canonical index of user-facing capabilities for runtime verification (`m-spec-and-loop verify`) and harness upkeep (`m-spec-and-loop maintain`). Every OpenSpec change that adds or modifies a user-facing surface MUST update the matching feature file here.

| Feature | Entry Point / Route | Owning Paths | Owner |
| :--- | :--- | :--- | :--- |
| [PvZ 3D Tetris Gameplay & Seed-Packet HUD](./pvz-tetris-gameplay.md) | `/` | `index.html`, `src/main.js`, `src/styles/main.css`, `src/engine/gameEngine.js`, `src/scene/lawnScene.js`, `src/ui/hud.js`, `src/ui/controls.js` | engineering |
| [Procedural Audio, Dynamic Atmosphere & Crazy Dave's Almanac](./pvz-audio-and-almanac.md) | `/` | `src/audio/`, `src/modes/`, `src/scene/dayNightCycle.js`, `src/ui/almanacModal.js` | engineering |
| [Bootstrap Manifest Smoke Test](./bootstrap-manifest-smoke-test.md) | `npm test` | `tests/smoke.test.js`, `vitest.config.js`, `package.json` | engineering |
| [Production Build and Preview Bundle](./production-build-preview.md) | `npm run build` | `package.json`, `vite.config.js`, `index.html`, `src/main.js`, `src/styles/main.css` | engineering |
| [Vite Development Server Delivery](./vite-dev-server-delivery.md) | `npm run dev` | `package.json`, `vite.config.js`, `index.html`, `src/main.js` | engineering |

## Maintenance

- Run `m-spec-and-loop maintain` to verify index hygiene and check that every owning path exists.
- Use `/create-verification-skill` and `/maintain-verification-skill` when adding new surfaces or refreshing recipes.
