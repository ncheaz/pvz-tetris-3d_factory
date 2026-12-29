# Procedural Audio, Dynamic Atmosphere & Crazy Dave's Almanac

**Owning Paths:**
- `src/audio/soundEngine.js`
- `src/audio/lawnMusic.js`
- `src/audio/audioController.js`
- `src/styles/audio.css`
- `src/modes/modeRegistry.js`
- `src/scene/dayNightCycle.js`
- `src/ui/almanacModal.js`
- `src/styles/almanac.css`

## Sub-features

- Zero-asset procedural Web Audio SFX synthesizer (17 PvZ/Tetris sound recipes) and whimsical looping backyard lawn music sequencer with wave tempo & freeze modulation
- Top-bar HUD audio controls (`[data-testid="audio-toggle-btn"]`, `[data-testid="volume-slider"]`) persisting preferences in `localStorage` (`pvz-tetris-3d:audio`)
- Wave-driven Day -> Sunset -> Foggy Night 3D lighting/sky/fog cycle with glowing 3D fireflies, flickering Jack-o'-Lantern pumpkins, and `[data-testid="atmosphere-badge"]`
- Crazy Dave's Almanac modal (`[data-testid="almanac-btn"]`, `[data-testid="almanac-modal"]`) with Plants, Zombies, and Leaderboard & Badges tabs, auto-pausing gameplay and isolating global keyboard shortcuts while open

## How to get to it (user POV)

- Entry point: `/` (top Seed-Bank HUD extension slot `[data-testid="hud-extensions"]` after clicking `PLAY!`)
- Expected outcome: Audio mute/volume controls, Day/Sunset/Night atmosphere badge, and Almanac button all mount cleanly inside `[data-testid="hud-extensions"]` without overlapping; clicking Mute persists muted state; clicking Almanac pauses gameplay and switches between Plants, Zombies, and Leaderboard & Badges tabs; advancing waves updates the atmosphere phase.

## Driving it with chrome-devtools-mcp

Use the `chrome-devtools-factory` (or `chrome-devtools`) MCP server tools:

1. Navigate to the provided `Target URL`, click `[data-testid="start-game-btn"]`, and confirm `[data-testid="audio-toggle-btn"]`, `[data-testid="volume-slider"]`, `[data-testid="atmosphere-badge"]`, and `[data-testid="almanac-btn"]` are all visible inside `[data-testid="hud-extensions"]`.
2. Toggle `[data-testid="audio-toggle-btn"]` and verify `aria-pressed="true"` and `localStorage.getItem('pvz-tetris-3d:audio')` reflects muted state.
3. Click `[data-testid="almanac-btn"]` to open `[data-testid="almanac-modal"]`, verify Plants tab renders loaded `<img>` artwork for all 7 plants, click `[data-testid="almanac-tab-zombies"]` (verify loaded zombie emblem `<img>`) and `[data-testid="almanac-tab-leaderboard"]`, capture screenshot into `evidenceDir`, then click `[data-testid="almanac-close-btn"]` and verify gameplay resumes.
4. Assert zero console errors and zero network errors.

## Gotchas

- Never fetch external audio assets; all audio is synthesized via Web Audio API and must degrade cleanly when AudioContext is suspended in headless Chrome.
- `src/ui/**` must never import `three` (enforced by `no-ui-to-three` guardrail).
