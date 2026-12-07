# Spec Delta

## Purpose

Define the first static 3D arena scene: a readable blockout with a gameplay
camera, daylight, a route from the enemy entrance to the castle, and four future
tower platforms.

## ADDED Requirements

### Requirement: Arena scene entry point

The project SHALL provide a runnable arena scene at
`res://scenes/arena/Arena.tscn` whose root node is a `Node3D` named `Arena`.
Opening the scene SHALL not require a gameplay script or autoload.

#### Scenario: Arena scene opens

- **WHEN** the editor opens `res://scenes/arena/Arena.tscn`
- **THEN** the active scene root is a `Node3D` named `Arena`

#### Scenario: Arena scene runs

- **WHEN** the arena scene is launched from the editor
- **THEN** it renders without critical runtime errors

### Requirement: Arena coordinate and dimension convention

The arena SHALL use Godot's Y-up 3D coordinates, with the arena center at the
origin, the enemy entrance toward negative Z and the castle toward positive Z.
The initial blockout SHALL target approximately 64 units of width on X and 80
units of length on Z.

#### Scenario: Blockout orientation

- **WHEN** the blockout is inspected from above
- **THEN** the enemy entrance is on the negative-Z side and the castle is on the
  positive-Z side

#### Scenario: Initial arena dimensions

- **WHEN** the main playable bounds are measured in the blockout
- **THEN** they are approximately 64 units wide and 80 units long

### Requirement: Entrance-to-castle route

The blockout SHALL show a continuous road from the enemy entrance to the castle
gate. The road SHALL cross the river over a bridge and SHALL remain visually
distinguishable from the terrain and water.

#### Scenario: Route continuity

- **WHEN** the road is followed from the enemy entrance
- **THEN** it reaches the castle gate without gaps or accidental intersections
  with terrain or tower platforms

#### Scenario: River crossing

- **WHEN** the road meets the river
- **THEN** the bridge carries the road across the river

### Requirement: Four future tower platforms

The blockout SHALL include four visually distinct tower platforms near the road,
with enough space for a future tower model and without blocking the road.

#### Scenario: Platform visibility

- **WHEN** the arena is viewed from the gameplay camera
- **THEN** all four tower platforms are visible and distinguishable from the
  terrain

#### Scenario: Platform clearance

- **WHEN** the road route is inspected
- **THEN** no tower platform overlaps or obstructs it

### Requirement: Gameplay camera framing

The arena SHALL include an active gameplay camera that frames the complete
playable area, including the road, castle and all four tower platforms. The
initial field of view SHALL be approximately 45--50 degrees.

#### Scenario: Initial camera view

- **WHEN** the arena opens and the gameplay camera is active
- **THEN** the road, castle and four tower platforms are visible in the frame

#### Scenario: Camera readability

- **WHEN** the arena is viewed from the gameplay camera
- **THEN** road turns and the castle gate remain visually readable

### Requirement: Daylight and environment baseline

The arena SHALL include one directional sun light and a basic environment that
produce a bright daytime scene with readable silhouettes and without expensive
post-processing.

#### Scenario: Daylight scene

- **WHEN** the arena renders with the default environment
- **THEN** the terrain, road, bridge, castle and platforms are visible under a
  consistent daylight setup

#### Scenario: No expensive default effects

- **WHEN** the default Arena v0.1 scene is launched
- **THEN** it does not depend on heavy post-processing or multiple real-time
  shadow-casting lights

### Requirement: Arena v0.1 scope boundary

Arena v0.1 SHALL remain a static environment and level-design milestone. It
SHALL NOT add enemy movement, tower construction, combat, waves, economy, UI or
audio.

#### Scenario: Static milestone scene

- **WHEN** the Arena v0.1 scene tree is inspected
- **THEN** it contains environment, camera and lighting content only, without
  gameplay systems or interactive tower placement

#### Scenario: Existing smoke test preserved

- **WHEN** the arena is created
- **THEN** `res://scenes/test/TestScene.tscn` remains an independent smoke test
  and is not modified by this change
