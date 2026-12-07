# Tasks

## 1. Preflight and baseline

- [ ] 1.1 Run `godot_health_check` and confirm `bridge_connected: true`, `editor_status: ready`, and `bridge_bind_error: null`
- [ ] 1.2 Inspect `get_project_info`, `get_active_scene`, and `get_scene_tree`; confirm `scenes/arena/Arena.tscn` does not exist and `scenes/test/TestScene.tscn` is the untouched smoke test
- [ ] 1.3 Check `project.godot` and record that no main scene, autoload, input map, or renderer change is part of this task

## 2. Arena scene scaffold

- [ ] 2.1 Create `res://scenes/arena/Arena.tscn` with root `Arena` (`Node3D`) and verify the scene opens with the correct root
- [ ] 2.2 Add `Environment` (`Node3D`) and `Lighting` (`Node3D`) group nodes; verify them with `get_scene_tree`
- [ ] 2.3 Add `Camera` (`Camera3D`), set `current = true`, initial position around `(0, 32, 38)`, rotation toward the arena center, and FOV in the 45–50 degree range; verify the properties with `get_node_property`
- [ ] 2.4 Add `Sun` (`DirectionalLight3D`) and a basic `WorldEnvironment`; verify both nodes and a daylight setup without heavy post-processing

## 3. Blockout geometry

- [ ] 3.1 Add `TerrainBlockout` with an approximately 64 × 80 ground area, outer boundary masses, and room for the road and platforms; verify the measured bounds
- [ ] 3.2 Add `RiverBlockout` crossing the valley roughly along X with visible banks and an 8–10 unit width; verify its position and width
- [ ] 3.3 Add `BridgeBlockout` aligned with the road and approximately 6 units wide; verify it spans the river
- [ ] 3.4 Add `RoadBlockout` as a continuous approximately 5 unit wide route from negative-Z entrance to the castle gate, crossing the bridge without intersecting platforms; verify the route visually and with scene inspection
- [ ] 3.5 Add `CastleBlockout` near positive Z with a gate facing the incoming road; verify the gate alignment and visibility
- [ ] 3.6 Add exactly four tower platform placeholders near the road with clearance for future towers and no overlap with the road; verify the count and positions

## 4. Materials and readability pass

- [ ] 4.1 Apply a small shared palette of simple materials for grass, dirt, water, stone and wood; verify the road, river, bridge, castle and platforms remain distinguishable
- [ ] 4.2 Inspect the arena from the gameplay camera and adjust camera height, distance, rotation or FOV until the full route, castle and four platforms are readable; verify with the running scene or an editor screenshot

## 5. Validation and documentation

- [ ] 5.1 Save the scene and confirm `get_active_scene` reports `dirty: false` with `res://scenes/arena/Arena.tscn`
- [ ] 5.2 Launch the scene through `godot_runtime_play_scene`, confirm it starts, collect available output/errors, then stop it with `godot_runtime_stop_scene`; if the runtime probe prevents live inspection, report the limitation and use the documented visual fallback without adding the autoload
- [ ] 5.3 Inspect the final scene tree and verify there are no gameplay scripts, enemy/tower/combat/wave/economy/UI/audio systems, and no changes to `TestScene.tscn` or `project.godot`
- [ ] 5.4 Update the current-status notes in `README.md` and `AGENTS.md` to state that the Arena v0.1 blockout exists and `feature-001` is complete; verify the documented scene path matches `res://scenes/arena/Arena.tscn`
