# Specification: Dynamic Atmosphere, Almanac, Leaderboard, and Polish

## ADDED Requirements

### Requirement: Wave-Driven Day, Sunset, and Foggy Night 3D Atmosphere
The atmosphere controller (`src/scene/dayNightCycle.js`, `src/modes/modeRegistry.js`) MUST map waves to three visual phases (`day` for waves 1-2, `sunset` for waves 3-4, `night` for waves 5-6, cycling thereafter), smoothly interpolate 3D Three.js sky/fog/sunlight/hemisphere lighting, illuminate 3D fireflies and carved pumpkin lanterns during Sunset/Night, and display the active phase in `[data-testid="atmosphere-badge"]`.

#### Scenario: Advancing from Wave 1 to Wave 3 and Wave 5 transitions atmosphere phases
- **GIVEN** a live game running on Wave 1
- **WHEN** the atmosphere updates for Wave 1, Wave 3, and Wave 5
- **THEN** `[data-testid="atmosphere-badge"]` and `window.__PVZ_TETRIS__.atmosphere.getState().phase` MUST report `'day'` at Wave 1, `'sunset'` at Wave 3, and `'night'` at Wave 5 with zero console errors

### Requirement: Crazy Dave's Almanac, Achievements, and Per-Mode Top-10 Leaderboard
The Almanac UI (`src/ui/almanacModal.js`) and `LeaderboardStore` (`src/modes/modeRegistry.js`) MUST mount `[data-testid="almanac-btn"]` inside `[data-testid="hud-extensions"]`, open `[data-testid="almanac-modal"]` with working Plants, Zombies, and Leaderboard & Badges tabs, pause active gameplay while open, and persist per-mode top-10 scores and unlocked achievements in `localStorage`.

#### Scenario: Opening Crazy Dave's Almanac switches tabs and pauses gameplay cleanly
- **GIVEN** an active game running in Chrome
- **WHEN** the user clicks `[data-testid="almanac-btn"]`
- **THEN** `[data-testid="almanac-modal"]` MUST become visible and display all 7 plant entries on `[data-testid="almanac-tab-plants"]`
- **WHEN** the user clicks `[data-testid="almanac-tab-zombies"]` and `[data-testid="almanac-tab-leaderboard"]`
- **THEN** the modal MUST render the 4 zombie entries and the leaderboard/achievements view respectively
- **WHEN** the user clicks `[data-testid="almanac-close-btn"]`
- **THEN** `[data-testid="almanac-modal"]` MUST hide and gameplay MUST resume cleanly

### Requirement: Start-Screen Selected Mode Keyboard Fix (REV-001) and Improved 3D Camera Framing
Pressing `Enter` on the Start Screen MUST launch the mode currently selected in `GameHud` (`hud.getSelectedMode()`), focused start-screen buttons MUST NOT have keyboard activation hijacked by global `preventDefault()`, and the `'classic'` 3D camera MUST frame the full top rim of the Tetris well below the Seed-Bank HUD bar with unobstructed defenders.

#### Scenario: Selecting Zen Garden and pressing Enter starts Zen Garden mode
- **GIVEN** the Start Screen is visible in Chrome
- **WHEN** the user selects `[data-testid="mode-zen"]`, blurs the button, and presses `Enter`
- **THEN** the engine MUST start with `status === 'playing'` and `mode === 'zen'`
