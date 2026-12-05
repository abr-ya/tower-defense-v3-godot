# Arena v0.1 — Design Document

## 1. Overview

**Project:** TowerDefense-v3  
**Scene:** `res://scenes/arena/Arena.tscn`  
**Godot:** 4.7.2  
**Language:** GDScript  
**Art style:** Low-poly fantasy  
**Camera:** Angled 3D perspective  
**Environment:** Forest valley with river, bridge, winding road and castle

### Goal

Create a visually coherent 3D tower-defense arena that will serve as the foundation for future gameplay.

Arena v0.1 is an environment and level-design milestone. It does not include tower construction, combat, enemy waves or economy.

> **OpenSpec:** the canonical backlog is `openspec/backlog.md`. The numbered
> task breakdown for this document is in section 13. Promotion of a row into an
> active change is done with `openspec-propose`; this document remains the
> design source.

The arena must be designed for future gameplay:
- Enemies will follow a predefined road from the entrance to the castle.
- Four tower platforms will be used for future tower placement.
- The castle will represent the defended objective.
- The environment must remain readable from the gameplay camera.

## 2. Visual direction

### Art style

Stylized low-poly fantasy environment.

Visual characteristics:
- Clear geometric silhouettes.
- Simplified shapes and details.
- Moderate polygon counts.
- Bright but balanced colors.
- Consistent proportions between environment objects.
- Handcrafted appearance rather than photorealism.

### Color palette

| Element | Suggested color |
|---|---|
| Grass | Natural green |
| Hills | Darker green |
| Dirt road | Warm brown |
| River | Blue / turquoise |
| Rocks | Grey / muted brown |
| Castle | Light grey stone |
| Trees | Several shades of green |
| Bridge | Stone grey with wooden details |

Avoid excessively saturated colors. The road, river, castle and tower platforms must remain visually distinguishable.

## 3. Coordinate system

Use the standard Godot 3D coordinate system:

- X: horizontal width.
- Y: vertical height.
- Z: arena length.
- Y-up.
- The arena center is `(0, 0, 0)`.

Initial layout:
- Enemy entrance: negative Z.
- Castle: positive Z.
- River: crosses the valley approximately along the X axis.
- Main road: travels from negative Z to positive Z.
- Bridge: connects both sides of the river.

## 4. Arena dimensions

Initial blockout dimensions:

| Parameter | Value |
|---|---:|
| Arena width (X) | 64 units |
| Arena length (Z) | 80 units |
| Main ground level | Y = 0 |
| Approximate road width | 5 units |
| River width | 8–10 units |
| Bridge width | 6 units |
| Number of tower platforms | 4 |

These values are initial design targets, not immutable requirements.

The dimensions may be adjusted after camera and gameplay readability tests.

## 5. Top-down layout concept

Approximate layout, not to scale:

```text
                    NORTH (+Z)

              FOREST / HILLS
          T3                  T4

                   CASTLE
                 [ GATE ]
                     |
                 ROAD END
                     |
                /         \
               /           \
              /             \
        TOWER PLATFORM   FOREST
              \             /
               \           /
                \         /
              ===== BRIDGE =====
        ~~~~~~~~~ RIVER ~~~~~~~~~
              /             \
             /               \
        FOREST             TOWER
                            T2
               \           /
                \         /
                 \       /
                ENEMY ENTRANCE
                     |
                    T1

                    SOUTH (-Z)
```

The exact positions of the tower platforms and road bends will be refined during blockout.

## 6. Main environment components

### 6.1 Terrain

Requirements:
- Main terrain surface.
- Clearly defined arena boundaries.
- Gentle elevation changes.
- Hills around the outer edges of the valley.
- Enough relatively flat space for the road and tower platforms.

The terrain must not obstruct the camera or hide important gameplay elements.

For the first implementation, simple meshes are preferred over a complex terrain system.

### 6.2 Road

The road connects the enemy entrance to the castle gate.

Requirements:
- Continuous winding route.
- Approximately 5 units wide.
- Clearly distinguishable from grass.
- Smooth turns without abrupt visual corners.
- No accidental intersections with tower platforms.
- A path suitable for future enemy navigation.

The route should eventually be represented by a reusable Path3D / Curve3D or an equivalent path data structure.

For Arena v0.1, the road is visual geometry only. Enemy movement is out of scope.

### 6.3 River

Requirements:
- Crosses the valley approximately west to east.
- Visually separates two areas of the arena.
- Has visible banks.
- Uses a simple water material.
- Does not require animated waves or complex shaders.

The river should provide visual depth and help define the valley composition.

### 6.4 Bridge

Requirements:
- Connects both sides of the river.
- Aligns with the road.
- Has sufficient width for future enemies.
- Uses a low-poly medieval style.
- Has a readable silhouette from the gameplay camera.

Suggested design:
- Stone foundation.
- Simple stone or wooden deck.
- Low side barriers.

### 6.5 Castle

The castle is the final objective of the enemy route.

Requirements:
- Located near the northern end of the arena.
- Clearly visible from the gameplay camera.
- Main gate faces the incoming road.
- Simple medieval low-poly architecture.
- Visually distinguishable from surrounding terrain.

Initial components:
- Main gate.
- Central structure.
- Side towers.
- Defensive walls.

Detailed architecture can be added in later iterations.

### 6.6 Tower platforms

Four platforms are planned.

Requirements:
- Clearly visible and visually distinct.
- Located near the road.
- Do not obstruct enemy movement.
- Have enough room for future tower models.
- Remain visible from the gameplay camera.

The platforms are visual placeholders in Arena v0.1.

No construction interaction is implemented.

### 6.7 Vegetation

Initial vegetation types:
- Pine trees.
- Broadleaf trees.
- Bushes.
- Rocks.
- Small decorative grass elements.

Requirements:
- Forest frames the arena.
- Trees do not cover the road.
- Trees do not hide the castle.
- Trees do not obstruct tower platforms.
- Reusable models should be instanced rather than duplicated unnecessarily.

## 7. Camera

Camera type: angled perspective 3D camera.

The camera should provide:
- Clear visibility of the entire gameplay area.
- Enough depth to make the valley feel three-dimensional.
- Readable road turns.
- Visibility of the castle and all four tower platforms.
- A balanced view of the environment.

Initial camera target:
- Arena center: approximately `(0, 0, 0)`.

Initial camera position can be tested around:
- X: 0
- Y: 32
- Z: 38

Initial field of view:
- Approximately 45–50 degrees.

These are starting values. Final values must be determined through visual testing.

Avoid excessive perspective distortion. The road should remain readable across the full arena.

## 8. Lighting and atmosphere

Initial lighting:
- One DirectionalLight3D as the main sun.
- WorldEnvironment with a simple background.
- Soft or moderate shadows where supported.
- No expensive post-processing by default.

Desired atmosphere:
- Bright daytime.
- Clear visibility.
- Warm fantasy environment.
- Moderate contrast between foreground and background.

## 9. Technical requirements

### Rendering

The project currently uses Forward+.

The target platforms are:
- Desktop.
- Web in a later milestone.

The arena should avoid unnecessary rendering complexity.

Consider:
- Reusing meshes and materials.
- Instancing repeated vegetation.
- Keeping polygon counts reasonable.
- Avoiding excessive real-time lights.
- Avoiding unnecessarily large textures.
- Avoiding expensive shaders.

Do not change the renderer or project-wide settings without explicit approval.

### Asset workflow

Preferred workflow:
- Blender: reusable 3D models.
- GLB/glTF 2.0: model exchange format.
- Godot: scene composition, materials, lighting and gameplay integration.

Simple blockout geometry should be created directly in Godot.

Do not create detailed Blender assets before the overall composition is approved.

### MCP workflow

Use the existing Godot Editor MCP connection.

Before modifying the project:
1. Check bridge connectivity.
2. Inspect the active scene and project structure.
3. Inspect existing resources before creating replacements.

After modifying the project:
1. Inspect the scene tree.
2. Verify important node properties.
3. Save the scene.
4. Confirm `dirty: false`.
5. Launch the scene when appropriate.
6. Report errors and limitations honestly.

Do not add MCPRuntimeProbe or modify `project.godot` without explicit approval.

## 10. Scope of Arena v0.1

Included:
- Arena scene structure.
- Terrain.
- Road.
- River.
- Bridge.
- Castle.
- Four tower platforms.
- Vegetation.
- Basic materials.
- Lighting.
- Gameplay camera.
- Performance checks.

Not included:
- Enemy movement.
- Tower construction.
- Tower targeting.
- Projectiles.
- Damage and health.
- Waves.
- Economy.
- User interface.
- Sound effects.
- Advanced water shaders.
- Advanced animation.
- Detailed character models.

## 11. Definition of Done

Arena v0.1 is complete when:

- The arena scene opens and runs.
- The terrain and valley are visually coherent.
- The road connects the enemy entrance to the castle.
- The road crosses the river using the bridge.
- The castle gate is clearly visible.
- Four tower platforms are present.
- Vegetation frames the arena without hiding gameplay elements.
- The camera shows the complete gameplay composition.
- Materials and lighting form a consistent visual style.
- No critical runtime errors occur.
- Performance is acceptable on the target hardware.
- The scene is ready for the next milestone: MVP 1, including the first enemy moving along the road.

## 12. Design principles

1. Gameplay readability is more important than decorative detail.
2. Build the environment incrementally.
3. Prefer reusable components.
4. Keep the scene hierarchy understandable.
5. Avoid premature optimization, but consider performance from the beginning.
6. Validate every major visual change in the running game.
7. Do not expand scope without approval.

## 13. OpenSpec task breakdown

The OpenSpec backlog follows the numbering rules in `AGENTS.md`:
`<pool>-<3 digits>-<area>-<short-action>`.

These are proposed `feature-XXX` items, not active changes yet. Promote them in
order with `openspec-propose`; do not create several active changes for the same
scene area at once.

| ID | Scope | Depends on | Roadmap reference |
|---|---|---|---|
| `feature-001-arena-scene-blockout` | Create `res://scenes/arena/Arena.tscn` with root `Arena` (`Node3D`); establish coordinates, dimensions and blockout for entrance, castle, river, bridge, road and four tower platforms; add gameplay camera and basic sun/environment | — | Stage 1, steps 1–2 |
| `feature-002-arena-terrain-water` | Terrain, hills and cliff boundaries, river banks, river surface, bridge geometry and basic water material | `feature-001` | Stage 1, steps 3, 5 |
| `feature-003-arena-road-castle-platforms` | Winding visual road, castle with gate/walls/side towers, four clearly readable tower platforms | `feature-001`, `feature-002` | Stage 1, steps 4–6 |
| `feature-004-arena-vegetation-props` | Pine/broadleaf trees, bushes, rocks and low-poly fences; instancing and controlled variation | `feature-002`, `feature-003` | Stage 1, step 7 |
| `feature-005-arena-materials-lighting-polish` | Palette-based materials, final sun/shadow/WorldEnvironment setup, water and decorative details, readability polish | `feature-001`–`feature-004` | Stage 1, step 8 |
| `feature-006-arena-performance-validation` | Desktop Forward+ and Web Compatibility checks, performance review, and verification of the definition of done | `feature-001`–`feature-005` | Stage 1, step 9 and section 11 |

### Task acceptance notes

- `feature-001` is the first implementation change. It must produce a runnable
  blockout before detailed art work begins.
- `feature-002`–`feature-005` each update the same `Arena.tscn`; keep them
  sequential to avoid conflicting scene edits.
- `feature-006` is a verification/quality change, not a reason to expand the
  Arena v0.1 scope.
- Enemy movement, towers, combat, waves, economy, UI and audio remain outside
  Arena v0.1 even if a visual asset is tempting to add early.
- Before promoting any row, check `openspec/backlog.md` for the lowest unused
  number and use the same name for the change directory and git branch.
