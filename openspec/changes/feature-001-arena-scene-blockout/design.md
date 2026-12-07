# Design

## Context

See `proposal.md` for motivation. The project currently has a working Godot 4.7.2
project, an enabled Godot Editor MCP addon, and one isolated smoke-test scene at
`res://scenes/test/TestScene.tscn`. There is no arena scene, no main scene, and
no gameplay code.

Arena v0.1 is an environment milestone. Its design source is
`docs/ARENA_V0_1_DESIGN.md`; this change covers only the first blockout stage.

## Goals / Non-Goals

**Goals:**

- Produce one runnable `Arena.tscn` with a stable arena root and a readable
  blockout.
- Establish the coordinate system, initial dimensions, camera framing and
  daylight baseline that later Arena v0.1 changes build on.
- Keep the scene editable through Godot MCP and understandable in the editor.
- Prove the route from entrance to castle and the four future tower platforms
  before detailed environment art begins.

**Non-Goals:**

- Final terrain, vegetation, castle detail, materials or visual polish.
- Enemy movement, tower construction, targeting, combat, waves, economy, UI or
  audio.
- Blender asset production, export presets, renderer changes, autoloads or
  `project.godot` changes.
- Reusing or modifying `TestScene.tscn`.

## Decisions

### Separate arena scene, not an evolved smoke test

Create `res://scenes/arena/Arena.tscn` instead of converting `TestScene.tscn`.

Rationale: the smoke test proves MCP and basic rendering; the arena is a
product scene with a different lifecycle. Keeping them separate avoids carrying
test-only nodes into the milestone and preserves a known-good diagnostic scene.

Alternative considered: grow `TestScene.tscn` into the arena. Rejected because
it mixes diagnostic and product purposes and makes future smoke checks noisy.

### Primitive blockout before authored assets

Use Godot primitive meshes and simple shared materials for the first pass:
box/plane/cylinder-based terrain masses, road strip, river strip, bridge,
castle masses and four platform discs/boxes.

Rationale: composition, scale and camera readability are the risks this change
must resolve. Detailed Blender assets would add cost before the layout is
approved.

Alternative considered: import low-poly GLB assets immediately. Rejected for
this change; they can replace blockout nodes in later Arena v0.1 changes.

### Stable scene hierarchy for later changes

Use a small, predictable hierarchy:

```text
Arena (Node3D)
├── Environment (Node3D)
│   ├── TerrainBlockout
│   ├── RiverBlockout
│   ├── RoadBlockout
│   ├── BridgeBlockout
│   ├── CastleBlockout
│   └── TowerPlatforms
├── Lighting (Node3D)
│   ├── Sun (DirectionalLight3D)
│   └── WorldEnvironment
└── Camera (Camera3D)
```

Rationale: later terrain, road, castle, vegetation and polish changes can target
named groups without rebuilding the root. The design document's blockout order
maps directly to these groups.

### Camera and daylight as part of the blockout

Add the gameplay camera and basic daylight in this change, not later. Initial
camera target is the arena center, with starting values around position
`(0, 32, 38)` and a 45--50 degree field of view. Use one
`DirectionalLight3D` and a simple `WorldEnvironment` with a daylight background
and moderate shadows.

Rationale: without the intended camera and light, the blockout cannot be judged
for readability. Final values remain tunable after visual inspection.

### No arena script in this change

Place blockout nodes directly in the scene; do not add gameplay or build
scripts. Future changes that need procedural layout or gameplay data can add
scripts deliberately.

Rationale: this change is spatial composition, and an early script would add
coupling without solving a current problem.

## Risks / Trade-offs

- **Blockout looks unlike the final art** → Treat it as a composition contract,
  not a beauty pass; replace meshes incrementally in later Arena v0.1 changes.
- **Camera framing hides the castle or a platform** → Verify from the runtime
  camera, then adjust position/FOV before detailed art work.
- **Parallel edits conflict in one scene** → Keep Arena v0.1 changes sequential
  and use one active change for `Arena.tscn` at a time.
- **Primitive geometry inflates node count** → Group repeated blockout pieces and
  keep the first pass intentionally coarse.
- **MCP runtime screenshot needs `MCPRuntimeProbe`** → Do not add the autoload
  without approval; use editor inspection and the documented fallback for visual
  checks.

## Migration Plan

1. Create `scenes/arena/` and `Arena.tscn`; no existing scene is moved or
   overwritten.
2. Add blockout groups, camera and lighting; save the scene and verify it opens.
3. Roll back by deleting the new scene and folder if the layout is rejected;
   `TestScene.tscn` and `project.godot` remain untouched.
4. Later Arena v0.1 changes modify the same scene sequentially.

## Open Questions

- Exact road bend positions and platform coordinates can be tuned after the
  first camera/readability pass; they do not change the spec or approach.
- Final camera height, distance and FOV can be adjusted after runtime visual
  inspection; the initial range remains the design baseline.
