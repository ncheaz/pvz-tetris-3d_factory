# Specification: Tetris Engine

## ADDED Requirements

### Requirement: Guideline 10x20 Tetris Board and 7-Bag Plant Tetrominoes
The engine MUST maintain a 10-column by 22-row matrix (20 visible rows plus 2 hidden spawn rows) and deal all 7 Plants vs. Zombies plant tetrominoes (`I`, `O`, `T`, `S`, `Z`, `J`, `L`) using a deterministic 7-bag randomizer so no piece type appears twice before all 7 have been dealt.

#### Scenario: Seeded 7-bag deals every plant exactly once per bag
- **GIVEN** a newly initialized `GameEngine` with seed `42`
- **WHEN** the first 7 pieces are drawn from the bag
- **THEN** the set of drawn piece types MUST equal `{I, O, T, S, Z, J, L}` with size 7

### Requirement: Super Rotation System (SRS) with Wall Kicks and T-Spin Classification
The engine MUST rotate pieces clockwise and counterclockwise using SRS wall-kick offset tables (distinct tables for `JLSTZ` and `I`) and classify T-Spin (`full` or `mini`) when a `T` (Sunflower) piece locks immediately following a rotation with at least 3 diagonal corners around its center occupied or out of bounds.

#### Scenario: Wall kick allows rotating an I-piece flush against the left wall
- **GIVEN** an active vertical `I` piece positioned at column 0 against the left wall
- **WHEN** `rotateCW()` is called
- **THEN** the piece MUST kick rightward into a valid horizontal position without overlapping walls or existing blocks

#### Scenario: T-Spin Full detection awards T-Spin bonus points
- **GIVEN** a T-slot cavity with 3 occupied diagonal corners around the `T` piece center
- **WHEN** the `T` piece rotates into the slot and locks clearing 2 lines
- **THEN** the engine MUST award T-Spin Double points (`1200 * level`) and emit a `tSpin` event

### Requirement: Hold Piece, Next Queue, Ghost Projection, and Lock Delay
The engine MUST provide a 4-piece Next preview queue, a Hold slot usable once per locked piece, a deterministic `ghostY` landing projection matching `hardDrop()`, and a 500ms lock delay resettable up to 15 times on horizontal movement or rotation.

#### Scenario: Hold swap locks until the replacement piece is dropped
- **GIVEN** a running game with an active piece and empty hold slot
- **WHEN** `hold()` is invoked once
- **THEN** the active piece moves into `hold`, the next piece becomes active, and a second immediate `hold()` before locking MUST be ignored
- **AND** after `hardDrop()` locks the piece, `hold()` MUST become usable again
