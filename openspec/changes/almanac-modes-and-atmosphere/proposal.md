# Proposal: Dynamic Day/Sunset/Night Lawn Atmosphere, Crazy Dave's Almanac, Achievements & Polish

## Summary

Elevate **Lawnfall: Plants vs. Zombies 3D Tetris** with rich PvZ progression bells and whistles plus Wave 1 visual & keyboard polish:

1. **Dynamic Day -> Sunset -> Foggy Night 3D Atmosphere (`src/scene/dayNightCycle.js`)**: As waves progress (Waves 1-2: Sunny Day, Waves 3-4: Golden Sunset, Waves 5+: Spooky Foggy Night, cycling every 2 waves), the Three.js sky, directional sunlight, hemisphere light, and scene fog smoothly transition, while glowing 3D **fireflies** drift over the lawn and flickering **carved pumpkin lanterns** light up beside the garden planter well!
2. **Crazy Dave's Almanac, Achievements & Per-Mode Top-10 Leaderboard (`src/modes/modeRegistry.js`, `src/ui/almanacModal.js`)**:
   - Interactive parchment Almanac modal accessible from the HUD top bar (`[data-testid="almanac-btn"]`) with 3 tabs: **Plants** (all 7 plant tetrominoes with traits & Crazy Dave quips), **Zombies** (all 4 zombie archetypes with HP/speed & counter tips), and **Leaderboard & Badges** (per-mode Top-10 persisted scores + 6 unlockable PvZ Achievements).
3. **Wave 1 Visual Framing & Reviewer (`REV-001`) Polish**:
   - Pull back the `'classic'` 3D camera slightly (`z = 30.8`) and shift garden-rim defenders outward (`x = 6.45`) so the top wooden border of the Tetris well sits cleanly below the Seed-Bank HUD bar and the Sunflower/Peashooters are completely unobstructed.
   - Fix Wave 1 Reviewer finding `REV-001`: pressing `Enter` on the Start Screen starts the HUD's selected mode (`hud.getSelectedMode()`) rather than always defaulting to `'adventure'`, and focused buttons receive native keyboard activation without global `preventDefault()` hijacking.

## Scope

- `src/modes/modeRegistry.js` (new) — Mode definitions, wave atmosphere schedule, 6 PvZ achievement definitions + evaluation, per-mode Top-10 `localStorage` leaderboard (`'pvz-tetris-3d:leaderboard'`, `'pvz-tetris-3d:achievements'`)
- `src/scene/dayNightCycle.js` (new) — Three.js atmosphere controller (`DayNightCycle`) attaching to `scene.getAtmosphereHooks()` with smooth lighting/sky/fog transitions, 3D fireflies, and 3D glowing pumpkin lanterns
- `src/ui/almanacModal.js` (new) — Crazy Dave's Almanac & Leaderboard modal + top-bar `[data-testid="almanac-btn"]` and `[data-testid="atmosphere-badge"]` mounted into `[data-testid="hud-extensions"]` (ZERO imports of `three` per `no-ui-to-three` guardrail)
- `src/styles/almanac.css` (new) — Dedicated parchment Almanac & badge styling (zero edits to `src/styles/main.css`)
- `src/scene/lawnScene.js` — Polish `CAMERA_PRESETS.classic` framing (`[1.8, 11.4, 30.8]`) & `DEFENDER_POSITIONS` (`x: 6.45`)
- `src/ui/hud.js`, `src/ui/controls.js` — Fix `REV-001` (`getSelectedMode()` + non-hijacking focus guard on interactive elements)
- `src/main.js` — Wire `DayNightCycle`, `ModeRegistry`, and `AlmanacModal` ONLY at `// @extension:modes-atmosphere` (leaving `// @extension:audio` untouched for conflict-free parallel merge)
- `tests/modes-atmosphere.test.js` (new)

## Non-Goals

- Web Audio SFX or background music (handled in parallel by `synth-audio-and-juice`).
- Modifying `src/engine/**`, `src/audio/**`, or `src/styles/main.css`.
