# Proposal: Procedural PvZ Web Audio Synthesizer & Musical Juice

## Summary

Add a zero-asset, pure Web Audio API sound effects synthesizer and whimsical Plants vs. Zombies-inspired backyard lawn music loop to **Lawnfall: PvZ 3D Tetris**, wired cleanly into `GameEngine`'s event bus and mounted into the HUD top-bar extension slot (`[data-testid="hud-extensions"]`).

## Scope

- `src/audio/soundEngine.js` (new) — Procedural Web Audio synthesizer for all gameplay & PvZ SFX (move, rotate, soft/hard drop, piece lock, pea shot volley, zombie hit/defeat, sun chime, Single/Double/Triple/Tetris fanfare, T-Spin frost burst, Cherry Bomb boom, Ice-Shroom crystalline freeze, Jalapeno sizzle, Lawnmower engine roar, Wave approaching horn, Game Over "brains" jingle)
- `src/audio/lawnMusic.js` (new) — Whimsical looping pizzicato/marimba PvZ-style backyard lawn melody sequencer with tempo scaling across waves and pause/freeze modulation
- `src/audio/audioController.js` (new) — Event-bus bridge + compact HUD audio control widget (`[data-testid="audio-toggle-btn"]`, `[data-testid="volume-slider"]`), `localStorage` mute/volume persistence, lazy browser autoplay unlock on user gesture, and `window.__PVZ_TETRIS__.audio` inspection API
- `src/styles/audio.css` (new) — Dedicated PvZ wooden-button styling for audio controls (zero edits to `src/styles/main.css`)
- `src/main.js` — Wire `createAudioController` at the `// @extension:audio` hook
- `tests/audio.test.js` (new) — Unit & DOM tests verifying procedural SFX dispatch, music scheduler lifecycle, mute/volume persistence, and graceful headless/no-WebAudio degradation

## Non-Goals

- External `.mp3` / `.wav` / `.ogg` audio file downloads (all audio is procedurally synthesized so zero network 404s can occur).
- Editing `src/engine/**` beyond minimal additive event emissions needed to wire existing SFX: `GameEngine` emits `pieceLock` from `_lockActive` (with a `hardDrop` flag) and `zombieHit` from `_damageZombie` on non-lethal hits, with no gameplay behavior changes. `src/scene/**`, `src/ui/**`, and `src/styles/main.css` stay completely untouched for conflict-free parallel execution alongside `almanac-modes-and-atmosphere`.

## Rollout Boundaries

- Must degrade gracefully (no exceptions or console errors) when `AudioContext` / `webkitAudioContext` is unavailable or suspended in headless Chrome/Node.
- Must persist user preferences under `localStorage` key `'pvz-tetris-3d:audio'` (`{ muted: boolean, volume: number }`).
