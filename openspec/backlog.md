# OpenSpec Backlog

Canonical design source for Arena v0.1:
`docs/ARENA_V0_1_DESIGN.md`.

Workflow and numbering rules: `AGENTS.md`.

The IDs below are reserved for planning and keep their numbers when promoted.
Rows stay `Proposed` until an active OpenSpec change is created; only then is
the row marked `In Progress`.

## Features

| ID | Status | Scope | Design reference |
|---|---|---|---|
| `feature-001-arena-scene-blockout` | In Progress | `Arena.tscn`, coordinates/dimensions, blockout, camera, basic lighting | Arena v0.1, sections 3–5, 7–8 |
| `feature-002-arena-terrain-water` | Proposed | Terrain, cliffs, river banks, river surface, bridge geometry, basic water material | Arena v0.1, sections 6.1, 6.3, 6.4 |
| `feature-003-arena-road-castle-platforms` | Proposed | Winding visual road, castle, four tower platforms | Arena v0.1, sections 6.2, 6.5, 6.6 |
| `feature-004-arena-vegetation-props` | Proposed | Trees, bushes, rocks, fences, instancing and variation | Arena v0.1, section 6.7 |
| `feature-005-arena-materials-lighting-polish` | Proposed | Materials, shadows, WorldEnvironment, water/decor polish | Arena v0.1, sections 2, 8 |
| `feature-006-arena-performance-validation` | Proposed | Desktop/Web validation, performance review, definition of done | Arena v0.1, sections 9, 11 |

## Rules

- Promote in dependency order; `feature-001` comes first.
- Use one active change for `Arena.tscn` at a time.
- `feature-002`–`feature-005` modify the same scene and must remain sequential.
- `feature-006` verifies the milestone; it does not expand its scope.
- Keep enemy movement, towers, combat, waves, economy, UI and audio out of
  Arena v0.1.
- Before promotion, confirm the lowest unused number in this file and use the
  same name for the OpenSpec change directory and git branch.
