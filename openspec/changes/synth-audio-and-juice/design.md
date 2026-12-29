# Design: Procedural Web Audio Synthesizer & Lawn Music Sequencer

## 1. Module Structure

```text
src/audio/
├── soundEngine.js      # SoundEngine class: Web Audio context management, master gain, 16 procedural SFX recipes
├── lawnMusic.js        # LawnMusicSequencer class: whimsical PvZ-style bass + marimba/pizzicato loop
└── audioController.js  # mountAudioController({ engine, hudExtensionsEl, onDispose }) -> HUD widget + event wiring
src/styles/
└── audio.css           # Styling for [data-testid="audio-controls"], mute toggle button, and volume slider
```

## 2. Procedural SFX Catalog (`src/audio/soundEngine.js`)

`SoundEngine` accepts `{ AudioContextClass, volume = 0.65, muted = false }` and lazily creates `AudioContext` on `unlock()` (first user pointer/key interaction) or when explicitly resumed:
- `isSupported()`: returns `true` iff an `AudioContext` constructor is available.
- `setMuted(bool)`, `toggleMute()`, `setVolume(0..1)`, `getState()` -> `{ supported, unlocked, muted, volume, playedCount, lastSound }`.
- `play(soundName, options)`: increments `playedCount` and records `lastSound = soundName` even if muted (or tracks `playedHistory` up to 30 entries) while skipping audio node scheduling when `muted === true` or `!context`.
- Supported SFX names (all synthesized via `OscillatorNode`, `GainNode`, `BiquadFilterNode`, and noise `AudioBuffer`s):
  - `'move'` — crisp woody click (short triangle 260Hz->180Hz, 35ms)
  - `'rotate'` — bright leaf whoosh/blip (sine 380Hz->580Hz, 55ms)
  - `'hardDrop'` — punchy thud (triangle 150Hz->48Hz + short noise burst, 95ms)
  - `'pieceLock'` — earthy planter tap (sine 190Hz->120Hz, 60ms)
  - `'peaVolley'` — bouncy PvZ pea-pop (sine 520Hz->780Hz->420Hz, 90ms)
  - `'lineClear'` — ascending garden arpeggio (1-4 notes scaling with `options.count`)
  - `'tetris'` — heroic 4-note chord fanfare + bright sparkle
  - `'tSpin'` — frosty crystalline shimmer (high triangle + sine fifths)
  - `'sunEarned'` — warm golden chime (sine 880Hz + 1320Hz bell decay)
  - `'zombieHit'` — muffled squash thump
  - `'zombieDefeated'` — comedic descending groan-poof (sawtooth 240Hz->95Hz lowpass)
  - `'cherryBomb'` — dramatic low boom + filtered noise explosion (320ms)
  - `'iceShroom'` — icy descending crystalline sweep + sparkle (280ms)
  - `'jalapeno'` — fiery bandpass noise sizzle + rising hiss (260ms)
  - `'lawnmower'` — rumbly sawtooth engine rev sweep (350ms)
  - `'waveApproaching'` — spooky brass-like warning horn
  - `'gameOver'` — comical descending minor "brains" jingle (4 notes)
- Must NEVER throw if `AudioContext` creation, `resume()`, or node scheduling throws (catch safely, mark `supported: false` only on hard init failure, zero `console.error` spam during normal autoplay lock).

## 3. Whimsical Lawn Music Sequencer (`src/audio/lawnMusic.js`)

`LawnMusicSequencer({ soundEngine })`:
- Plays a light, bouncy, whimsical 16-step minor-major PvZ backyard groove (jaunty pizzicato bass + cheerful syncopated melody notes) using `setInterval` scheduling into `soundEngine`'s `AudioContext` + master gain (at lower sub-gain `0.22` so SFX stay crisp).
- Methods: `start()`, `stop()`, `setWave(wave)` (subtle tempo shift `112..136 BPM`), `setFrozen(bool)` (drops tempo/pitch slightly during Ice-Shroom freeze), `isPlaying()`, `dispose()`.
- Automatically pauses scheduling when game is paused, idle, or muted.

## 4. HUD Widget & Engine Wiring (`src/audio/audioController.js` + `src/main.js`)

- `mountAudioController({ engine, mountEl, storage })`:
  - Imports `'../styles/audio.css'`.
  - Loads saved `{ muted, volume }` from `localStorage` key `'pvz-tetris-3d:audio'` (default `{ muted: false, volume: 0.65 }`).
  - Appends a compact wooden PvZ widget (`data-testid="audio-controls"`) into `mountEl` (`[data-testid="hud-extensions"]`):
    - Mute/Unmute button (`data-testid="audio-toggle-btn"`, `aria-pressed` reflects muted state, text shows speaker icon + `SFX ON` / `MUTED`).
    - Compact range slider (`data-testid="volume-slider"`, `min="0"`, `max="100"`, `value="65"`, `aria-label="Master Volume"`).
  - `GameEngine` emits `pieceLock` from `_lockActive` (with `payload.hardDrop` set by `hardDrop()`) and `zombieHit` from `_damageZombie` on non-lethal hits; `hardDrop` does not double-trigger SFX.
  - Subscribes to `engine.on('*', ...)` to map engine events to SFX & music state:
    - `pieceLock` -> `'pieceLock'` (or `'hardDrop'` if `payload.hardDrop`)
    - `lineClear` -> `'tetris'` if `payload.count >= 4`, else `'lineClear'`
    - `peaVolley` -> `'peaVolley'`
    - `tSpin` -> `'tSpin'`
    - `sunEarned` -> `'sunEarned'`
    - `zombieHit` -> `'zombieHit'`
    - `zombieDefeated` -> `'zombieDefeated'`
    - `powerUpUsed` -> `'cherryBomb'` | `'iceShroom'` | `'jalapeno'`
    - `lawnmowerTriggered` -> `'lawnmower'`
    - `waveCleared` / `waveStarted` -> `'waveApproaching'` + `music.setWave(wave)`
    - `gameOver` -> `'gameOver'` + `music.stop()`
  - Also attaches safe passive `pointerdown` / `keydown` unlock listener on `window` to call `soundEngine.unlock()` on first user gesture and start music when `engine.status === 'playing'`.
  - Exposes `{ soundEngine, music, syncState(snapshot), toggleMute, setVolume, getState, dispose }`.
- In `src/main.js` ONLY inside the `// @extension:audio` block (and minimal import + `dispose` call + exposing `audio` on `window.__PVZ_TETRIS__`):
  - Mount `audioController` into `document.querySelector('[data-testid="hud-extensions"]')`.
  - Call `audioController.syncState(snapshot)` in the frame loop (or via engine status changes) and `audioController.dispose()` on teardown.
