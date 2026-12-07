# TowerDefense-v3

Stylized 3D fantasy tower defence built with Godot 4.7.2 and GDScript.

## Status

- Godot project and Godot Editor MCP are configured.
- `res://scenes/test/TestScene.tscn` exists as the first 3D smoke test.
- Arena v0.1 is at the design/backlog stage:
  [`docs/ARENA_V0_1_DESIGN.md`](docs/ARENA_V0_1_DESIGN.md).
- No main scene is assigned yet.
- No gameplay systems (enemies, towers, combat, waves, economy, UI) are
  implemented yet.
- OpenSpec is initialized (`openspec/config.yaml`).
- Active change: `feature-001-arena-scene-blockout`. Planning artifacts are
  complete and validated; implementation has not started.

The next step is to apply `feature-001-arena-scene-blockout` from
[`openspec/backlog.md`](openspec/backlog.md).

## Stack

| Area | Technology |
|---|---|
| Engine | Godot 4.7.2 |
| Language | GDScript |
| 3D assets | Blender, glTF 2.0 / GLB |
| Editor integration | Godot Editor MCP, OpenCode |
| Desktop renderer | Forward+ |
| Web renderer | Compatibility |

## Requirements

- Godot executable:
  `/home/user/app/Godot_v4.7.2-stable_linux.x86_64`
- `GODOT_MCP_GODOT_BIN` pointing at that executable.
- Blender for reusable 3D assets.
- `uv` / `uvx` and `godot-editor-mcp`.
- Godot Editor MCP addon enabled in the project.
- OpenCode started from the project directory.

## Quick Start

1. Check the local OpenCode MCP config `opencode.json`. It is intentionally
   git-ignored because it contains a machine-specific absolute path.
   If it is missing or points at another project, recreate it:

   ```bash
   godot-editor-mcp config --client opencode \
     --project /home/user/games2026/tower-defense-v-3 \
     --write
   ```

2. Open the project in Godot.
3. Enable the `godot_mcp` editor plugin if it is not enabled.
4. Start OpenCode from the project directory.
5. Run `godot_health_check` and confirm:

   ```text
   bridge_connected: true
   editor_status: ready
   bridge_bind_error: null
   ```

Do not start a second `godot-editor-mcp` while OpenCode already manages one.
Only one process can own `127.0.0.1:9080`.

## Project Layout

```text
addons/godot_mcp/     Godot Editor MCP addon
docs/                 architecture, roadmap and Arena v0.1 backlog
openspec/             OpenSpec config and backlog
scenes/test/          first 3D smoke-test scene
scenes/arena/         planned Arena v0.1 scene (feature-001)
project.godot         Godot project settings
AGENTS.md             working rules for AI agents and contributors
```

## Documentation

- [`AGENTS.md`](AGENTS.md) — workflow, OpenSpec, Git and MCP rules.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — technical architecture.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — milestone plan and definition of done.
- [`docs/ARENA_V0_1_DESIGN.md`](docs/ARENA_V0_1_DESIGN.md) —
  Arena v0.1 design document and OpenSpec breakdown.
- [`openspec/backlog.md`](openspec/backlog.md) — canonical OpenSpec backlog.

## Validation

Useful checks:

```bash
# Project boot/import smoke check
"$GODOT_MCP_GODOT_BIN" --headless --path . --quit

# GDScript parse check (when a script changed)
"$GODOT_MCP_GODOT_BIN" --headless --path . --check-only \
  --script res://path/to/script.gd
```

Scene and runtime checks are performed through Godot MCP:

- `godot_health_check`
- `get_project_info`
- `get_active_scene`
- `get_scene_tree`
- `godot_runtime_play_scene` / `godot_runtime_stop_scene`

`godot_runtime_capture_game_screenshot` and live runtime inspection require the
`MCPRuntimeProbe` autoload. Do not add or change autoloads in `project.godot`
without explicit approval.

## Repository Notes

- `opencode.json`, `.agents/`, `.claude/`, `.cursor/`, `.opencode/` and
  `.godot/` are local and git-ignored.
- Do not commit without explicit approval.
- Preserve existing scenes, scripts and project settings unless the task
  explicitly requires changing them.
