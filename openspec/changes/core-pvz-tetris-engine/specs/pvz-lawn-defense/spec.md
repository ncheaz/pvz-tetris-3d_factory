# Specification: Plants vs. Zombies Lawn Defense

## ADDED Requirements

### Requirement: Marching Zombie Waves and Line-Clear Plant Volleys
The engine MUST spawn Plants vs. Zombies zombie archetypes (`basic`, `conehead`, `buckethead`, `flag`) across 5 lawn lanes and advance them toward the backyard porch over time; clearing Tetris lines MUST fire plant volleys that deal damage and knockback to zombies, with Tetris (4-line) clears triggering a board-wide Cherry Bomb volley and T-Spins chilling zombies.

#### Scenario: Clearing a line damages and knocks back the closest zombie
- **GIVEN** an active game in `adventure` mode with a `basic` zombie at `x = 0.6` and `hp = 30`
- **WHEN** the player completes a Single line clear
- **THEN** the zombie MUST take at least `35` damage, be defeated, increment `stats.zombiesDefeated`, and emit a `peaVolley` and `zombieDefeated` event

### Requirement: Sun Currency Economy and Seed-Packet Power-Ups
The engine MUST track Sun currency starting at `50`, award Sun on line clears (plus a Sunflower `T`-block bonus) and passive sky drops, and allow activating `cherryBomb` (`75` Sun), `iceShroom` (`50` Sun), and `jalapeno` (`60` Sun) power-ups when affordable.

#### Scenario: Activating Ice-Shroom deducts Sun and freezes gravity and zombies
- **GIVEN** an active game with `sun >= 50` and a marching zombie at `x = 0.7`
- **WHEN** `usePowerUp('iceShroom')` is called
- **THEN** `sun` MUST decrease by `50`, `freezeTimer` MUST be set to `6000` ms, and advancing `tick(2000)` MUST NOT move the zombie forward or drop the active piece

#### Scenario: Activating Cherry Bomb clears bottom rows and damages zombies
- **GIVEN** an active game with `sun >= 75`, occupied blocks on rows 20 and 21, and at least one zombie
- **WHEN** `usePowerUp('cherryBomb')` is called
- **THEN** `sun` MUST decrease by `75`, the bottom 2 non-empty rows MUST be cleared, zombies MUST take `150` damage, and a `powerUpUsed` event MUST be emitted

### Requirement: Lawnmower Last-Chance Defense and Game Over Conditions
The engine MUST start with `2` lawnmowers; when a zombie reaches `x <= 0` in `adventure` or `blitz` mode, a lawnmower MUST automatically trigger to sweep approaching zombies before a subsequent breach with `0` lawnmowers triggers `gameover` with reason `'zombies'`.

#### Scenario: Lawnmower saves the player once before brains are eaten
- **GIVEN** a game with `lawnmowers = 1` and a zombie advancing past `x = 0`
- **WHEN** `tick()` processes the breach
- **THEN** `lawnmowers` MUST decrement to `0`, zombies with `x < 0.45` MUST be cleared, `status` MUST remain `'playing'`, and a `lawnmowerTriggered` event MUST fire
- **AND** when a later zombie breaches `x <= 0` with `lawnmowers = 0`, `status` MUST transition to `'gameover'` with `gameOverReason === 'zombies'`
