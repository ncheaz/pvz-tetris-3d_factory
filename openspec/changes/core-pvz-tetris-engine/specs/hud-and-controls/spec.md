# Specification: PvZ Seed-Packet HUD and Controls

## ADDED Requirements

### Requirement: Title Screen, Live Seed-Packet HUD, Pause, and Game Over Overlays
The UI layer (`src/ui/`) MUST present a PvZ-themed Title Screen with mode selection (`Adventure Waves`, `Zen Garden`, `Crazy Dave Blitz`), transition to a live Seed-Packet HUD when `PLAY!` is clicked, display Sun, Score, High Score, Level, Lines, Wave, Lawnmowers, Hold piece, Next 4 pieces, and 3 interactive Power-Up seed packets, and provide Pause (`P`/`Escape`) and Game Over restart flows.

#### Scenario: Starting, playing, pausing, and restarting from the browser UI
- **GIVEN** the user navigates to `/`
- **WHEN** the user clicks `[data-testid="start-game-btn"]`
- **THEN** `[data-testid="start-screen"]` MUST hide, `[data-testid="gameplay-hud"]` MUST become visible, `[data-testid="sun-count"]` MUST show `50`, and pressing `Space` MUST hard-drop the active piece and increase `[data-testid="score-value"]` above `0`
- **WHEN** the user clicks `[data-testid="pause-btn"]`
- **THEN** `[data-testid="pause-overlay"]` MUST become visible and gameplay ticks MUST pause until resumed

### Requirement: Clean Extension Mount Points for Parallel Specs
The HUD and `src/main.js` MUST provide a `[data-testid="hud-extensions"]` container in the top bar and clearly commented extension hooks (`// @extension:audio` and `// @extension:modes-atmosphere`) so downstream specs attach audio controls, atmosphere lighting, and the Almanac modal cleanly.

#### Scenario: HUD exposes the top-bar extension mount element
- **GIVEN** the application is rendered in the browser
- **WHEN** inspecting the gameplay HUD DOM
- **THEN** an element matching `[data-testid="hud-extensions"]` MUST exist inside `[data-testid="gameplay-hud"]`
