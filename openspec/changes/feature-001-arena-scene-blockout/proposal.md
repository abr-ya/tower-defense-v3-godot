# Proposal

## Why

Arena v0.1 is the first playable visual milestone, but the project currently has
only the minimal `TestScene.tscn` smoke test. Before terrain, vegetation and
castle detail are built, the project needs one runnable arena scene with a
clear coordinate system, readable gameplay camera, basic lighting, and a
blockout that proves the route from the enemy entrance to the castle.

## What Changes

- Create `res://scenes/arena/Arena.tscn` with a root `Arena` node of type
  `Node3D`.
- Establish the arena coordinate convention and initial dimensions from the
  Arena v0.1 design: X width, Z length, Y up, entrance at negative Z, castle at
  positive Z.
- Add simple blockout geometry for the entrance, castle, river, bridge, road,
  and four future tower platforms.
- Add a gameplay `Camera3D` that frames the complete arena and keeps the road,
  castle, and four platforms readable.
- Add a `DirectionalLight3D` and a basic `WorldEnvironment` suitable for an
  initial daytime lighting pass.
- Keep the scene free of enemy movement, tower construction, combat, waves,
  economy, UI and audio.

## Capabilities

### New Capabilities

- `arena`: the arena scene contract, initial coordinate/dimension conventions,
  gameplay camera framing, daylight setup, and the Arena v0.1 blockout layout.

### Modified Capabilities

None.

## Impact

- New scene: `res://scenes/arena/Arena.tscn`.
- New `scenes/arena/` directory and blockout-only meshes/materials as needed.
- No gameplay scripts, autoloads, input actions, main-scene assignment,
  renderer changes, or `project.godot` changes.
- `TestScene.tscn` remains an isolated MCP/render smoke test and is not modified.
- Documentation may be updated only to record the new scene path and current
  milestone status.
