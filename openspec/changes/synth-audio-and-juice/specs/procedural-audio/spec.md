# Specification: Procedural Audio and Lawn Music

## ADDED Requirements

### Requirement: Zero-Asset Web Audio SFX Synthesizer
The audio layer (`src/audio/soundEngine.js`) MUST synthesize all PvZ Tetris sound effects procedurally via the Web Audio API without fetching external media files, track sound telemetry (`playedCount`, `lastSound`), support mute and volume controls (`0..1`), and degrade cleanly without throwing when Web Audio is unavailable.

#### Scenario: SoundEngine records SFX triggers and respects mute state
- **GIVEN** a `SoundEngine` initialized with a mock or headless environment
- **WHEN** `play('cherryBomb')` is invoked
- **THEN** `getState().playedCount` MUST increment by `1` and `getState().lastSound` MUST equal `'cherryBomb'`
- **WHEN** `toggleMute()` is called
- **THEN** `getState().muted` MUST become `true` and subsequent `play()` calls MUST NOT schedule audio oscillator output while remaining error-free

### Requirement: Whimsical Lawn Music Sequencer and Engine Event Wiring
The audio controller (`src/audio/audioController.js`, `src/audio/lawnMusic.js`) MUST subscribe to `GameEngine` events (`pieceLock`, `lineClear`, `peaVolley`, `tSpin`, `sunEarned`, `zombieHit`, `zombieDefeated`, `powerUpUsed`, `lawnmowerTriggered`, `gameOver`), trigger matching procedural SFX, modulate the backyard lawn music loop across game states, and mount interactive controls inside `[data-testid="hud-extensions"]`. `GameEngine` MUST emit `pieceLock` on every lock (carrying `hardDrop: true` when triggered by `hardDrop()`) and `zombieHit` on non-lethal zombie damage so these SFX are reachable in live gameplay.

#### Scenario: Mute toggle and volume slider work in live browser HUD and persist
- **GIVEN** the game is loaded and started in Chrome
- **WHEN** the user clicks `[data-testid="audio-toggle-btn"]`
- **THEN** `[data-testid="audio-toggle-btn"]` MUST toggle `aria-pressed` to `"true"`, update its label to reflect muted state, persist `{ muted: true }` to `localStorage` under `'pvz-tetris-3d:audio'`, and produce zero console or network errors
- **AND** adjusting `[data-testid="volume-slider"]` MUST update `window.__PVZ_TETRIS__.audio.getState().volume` accordingly
