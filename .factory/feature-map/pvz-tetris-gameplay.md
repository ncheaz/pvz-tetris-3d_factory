# PvZ 3D Tetris Gameplay & Seed-Packet HUD

**Owning Paths:**
- `index.html`
- `src/main.js`
- `src/styles/main.css`
- `src/engine/gameEngine.js`
- `src/scene/lawnScene.js`
- `src/ui/hud.js`
- `src/ui/controls.js`

## Sub-features

- Start Title Screen with mode selector (`Adventure Waves`, `Zen Garden`, `Crazy Dave Blitz`) and `PLAY!` launch button
- Three.js 3D backyard lawn scene with recessed 10x20 garden-planter well, 7 textured PvZ plant tetrominoes, ghost piece, animated zombies, Peashooter defenders, lawnmowers, and 3 switchable camera presets (`classic`, `isometric`, `dramatic`)
- Live PvZ Seed-Packet HUD (Sun currency, Cherry Bomb / Ice-Shroom / Jalapeno power-ups, Hold, Next 4 queue, Score, Level, Lines, Wave, Lawnmowers, Zombie threat)
- Keyboard controls (move, rotate, hard drop, hold, power-ups, camera toggle, pause) and Pause / Game Over restart flows

## How to get to it (user POV)

- Entry point: `/` (served at the dynamically allocated `Target URL`, e.g. `http://127.0.0.1:<PORT>/`)
- Expected outcome: The 3D backyard lawn renders inside `#canvas-container` with zero console or network errors; clicking `PLAY!` starts gameplay, keyboard actions move/drop/hold pieces and increase score, clicking Ice-Shroom deducts Sun and freezes the board, cycling camera updates camera preset, and pause/resume works cleanly.

## Driving it with chrome-devtools-mcp

Use the `chrome-devtools-factory` (or `chrome-devtools`) MCP server tools:

1. Call `navigate_page` to the provided `Target URL` (e.g., `http://127.0.0.1:<PORT>/`) and wait briefly for WebGL/Three.js initialization.
2. Call `take_snapshot` and assert `[data-testid="start-screen"]` and `[data-testid="start-game-btn"]` are visible and a non-zero `<canvas>` exists inside `#canvas-container`. Save screenshot `01-start-screen.png` into `evidenceDir`.
3. Click `[data-testid="start-game-btn"]` to enter active gameplay. Assert `[data-testid="gameplay-hud"]` is visible, `[data-testid="sun-count"]` reads `50`, `[data-testid="hud-extensions"]` exists, `window.__PVZ_TETRIS__.getRendererInfo()` reports `graphicsProfile === "aaa-pbr"`, `environmentEnabled === true`, and `loadedAssetsCount > 0`, and each power-up button (`powerup-cherry`, `powerup-ice`, `powerup-jalapeno`) renders a loaded `<img>` (`complete && naturalWidth > 0`). Save screenshot `02-active-gameplay.png` into `evidenceDir`.
4. Drive gameplay via `evaluate_script` or keyboard input (press `ArrowRight`, `ArrowUp`, `KeyC` for Hold, and `Space` for Hard Drop; verify `[data-testid="score-value"]` increases > 0 and `[data-testid="hold-preview"]` populates). Also test `[data-testid="powerup-ice"]` (50 Sun -> `sun-count` drops to 0 and `freezeTimer > 0`) and `[data-testid="camera-btn"]` (camera preset advances from `classic` to `isometric`). Save screenshot `03-after-actions-and-camera.png` into `evidenceDir`.
5. Click `[data-testid="pause-btn"]` and assert `[data-testid="pause-overlay"]` is visible; save screenshot `04-pause-overlay.png` into `evidenceDir`. Then click `[data-testid="resume-btn"]` and assert gameplay resumes.
6. Call `list_console_messages` and assert zero unexpected `error`-level messages. Call `list_network_requests` and assert zero unexpected 4xx/5xx failures. Save `console-messages.txt`, `network-requests.txt`, and `verification-notes.md` into `evidenceDir`.

## Gotchas

- Always verify against the exact dynamic `Target URL` provided by `m-spec-and-loop verify` (never hardcode port 5173).
- In this factory workspace, Chrome DevTools MCP tools are provided by the `chrome-devtools-factory` MCP server (`search({ namespace: "chrome-devtools-factory" })`).
- Headless Chrome uses SwiftShader WebGL (`preserveDrawingBuffer: true`); verify `window.__PVZ_TETRIS__.getRendererInfo()` reports a non-zero canvas size and zero WebGL exceptions.
