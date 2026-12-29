# Tasks: Procedural PvZ Web Audio Synthesizer & Musical Juice

## 1. Procedural Sound Engine & Lawn Music Sequencer

- [x] **1.1 Implement SoundEngine procedural Web Audio synthesizer and LawnMusicSequencer**
  - Scope: `src/audio/soundEngine.js` (new), `src/audio/lawnMusic.js` (new), `tests/audio.test.js` (new)
  - Change: Build `SoundEngine` with all 17 procedural Web Audio SFX recipes, master gain, mute/volume controls, lazy unlock, and safe no-WebAudio degradation; build `LawnMusicSequencer` with whimsical looping PvZ-style melody, wave tempo scaling, and freeze modulation.
  - Done when:
    - `npx vitest run tests/audio.test.js` exits 0 with unit tests verifying all SFX recipes with a mocked Web Audio context, mute suppression, volume clamping, headless/no-AudioContext safety, and music start/stop/wave/freeze lifecycle
  - Stop and hand off if:
    - Any required SFX identifier in `design.md` Section 2 conflicts with `specs/procedural-audio/spec.md`

## 2. Audio HUD Widget & Main Extension Wiring

- [x] **2.1 Implement AudioController HUD widget, audio styles, and wire into `src/main.js` at `@extension:audio`**
  - Scope: `src/audio/audioController.js` (new), `src/styles/audio.css` (new), `src/main.js`, `src/engine/gameEngine.js` (minimal additive `pieceLock`/`zombieHit` event emissions), `tests/audio.test.js`
  - Change: Build `mountAudioController` rendering `[data-testid="audio-controls"]`, `[data-testid="audio-toggle-btn"]`, and `[data-testid="volume-slider"]` inside `[data-testid="hud-extensions"]`, subscribing to `engine.on('*', ...)`, persisting mute/volume to `localStorage` `'pvz-tetris-3d:audio'`, wiring it cleanly inside `src/main.js`'s `// @extension:audio` block plus `window.__PVZ_TETRIS__.audio`, and emitting `pieceLock`/`zombieHit` from `GameEngine` so every mapped SFX is reachable; leave `src/scene/`, `src/ui/`, and `src/styles/main.css` untouched.
  - Done when:
    - `npx vitest run tests/audio.test.js` exits 0 covering DOM mount in `[data-testid="hud-extensions"]`, mute toggle `aria-pressed` & `localStorage` persistence, volume slider update, and engine event -> SFX dispatch
    - `npm test` exits 0 and `npm run build` exits 0
  - Stop and hand off if:
    - `src/main.js` lacks the `// @extension:audio` section or `[data-testid="hud-extensions"]` mount point

## Manual verification (operator-only, post-loop)

> Run after the loop completes and all implementer checkboxes are checked.

- [op] **Audition procedural SFX & backyard lawn music in desktop Chrome with speakers on**
  - Click `PLAY!`, drop pieces, clear a Tetris, activate Cherry Bomb & Ice-Shroom, toggle Mute, and adjust Volume slider to verify pleasant acoustic balance.
