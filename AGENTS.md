# AGENTS.md — TowerDefense-v3

# 1. Project Overview

## Project Description

TowerDefense-v3 is a 3D fantasy Tower Defence game developed with Godot.

The goal is to create a visually appealing fantasy battlefield with:
- A forest environment.
- Cliffs, rivers and bridges.
- A winding road leading to a castle.
- Enemy paths and tower construction spots.
- Different defensive towers and enemy types.
- Waves of enemies and castle defense mechanics.

The game should have stylized, high-quality 3D graphics while maintaining good performance.

## Technology Stack

| Component | Technology |
|---|---|
| Game engine | Godot 4.7.2 |
| Programming language | GDScript |
| 3D modeling | Blender |
| 3D asset format | glTF 2.0 / GLB |
| AI coding assistant | OpenCode |
| Editor integration | Godot Editor MCP |
| Main OS | Linux Mint |
| Target platforms | Desktop and Web |

## Project Location

Linux:

`/home/user/games2026/tower-defense-v-3`

Godot executable:

`/home/user/app/Godot_v4.7.2-stable_linux.x86_64`

## Source of Truth

Read these files before planning substantial work:

- `project.godot` — engine settings, autoloads, input map, renderer.
- `README.md` — setup, quick start and validation commands.
- `docs/ARCHITECTURE.md` — current architecture and scene/resource layout.
- `docs/ROADMAP.md` — planned increments and feature direction.
- `docs/ARENA_V0_1_DESIGN.md` — Arena v0.1 design and OpenSpec breakdown.
- `openspec/config.yaml` — durable OpenSpec context, when OpenSpec is initialized.
- `openspec/backlog.md` — canonical numbered backlog.
- the relevant `openspec/` change and spec files, when a change is active.

These files are the source of truth for reference material. Do not copy their
content into this file.

Write repository files (docs, code, comments, commit messages) in English
unless the user explicitly asks otherwise.

---

# 2. Game Concept

## Environment

The main battlefield is a fantasy forest arena.

Planned environment elements:
- Forest and trees.
- Rocky cliffs.
- Rivers and bridges.
- A winding road.
- Castle entrance.
- Tower construction platforms.
- Decorative environmental objects.

## Towers

Planned tower types:

1. Archer Tower
2. Catapult
3. Ice Mage Tower
4. Ballista

## Enemies

Planned enemy types:

1. Goblin
2. Orc
3. Armored Orc
4. Wyvern
5. Ogre (mini-boss)

---

# 3. Development Roadmap

Development must proceed incrementally.

Do not implement the entire game at once.

## Arena v0.1 — Basic 3D Test

Goals:
- Create a basic 3D scene.
- Test camera and lighting.
- Test materials and object scale.
- Check rendering performance.

## Arena v0.2 — Visual Arena / MVP 1

Goals:
- Create the complete basic battlefield.
- Add one goblin enemy.
- Make the goblin follow a predefined path.
- Add a simple event when the enemy reaches the castle.
- Add minimal HUD or debug information.
- Add a restart mechanism.

Important:

Do not implement towers, waves, economy or complex combat mechanics at this stage unless explicitly requested.

## MVP 2 — First Playable Tower Defence

Goals:
- Build towers on predefined platforms.
- Detect enemies within tower range.
- Attack enemies.
- Destroy enemies.
- Implement a simple enemy wave.
- Add castle health.
- Track enemies reaching the castle.
- Add win and lose conditions.
- Add restart functionality.
- Implement basic economy.

---

# 4. Development Principles

Follow these rules when working on the project.

1. Work incrementally.
2. Prefer simple solutions over unnecessary architecture.
3. Inspect the existing project before modifying files.
4. Do not overwrite existing scenes or scripts without checking their contents.
5. Keep scripts modular and readable.
6. Use Godot 4.7.2 compatible APIs.
7. Test changes in the actual Godot editor whenever possible.
8. Avoid unnecessary dependencies.
9. Do not create large systems before they are needed.
10. Explain significant architectural decisions.
11. Keep the game project cross-platform. Do not add OS-specific absolute paths,
    drive letters, home-directory paths, or platform-specific filesystem
    assumptions to scenes, resources, scripts, project settings, or imports.
    Use `res://`, `user://`, Godot path APIs, and relative project paths.
    Platform-specific code must be isolated behind a capability check and
    requires explicit approval when it is genuinely necessary.

Non-trivial feature work, behavior changes, scene/architecture changes, and
multi-file work follow the OpenSpec workflow in section 14. Small obvious fixes
may be implemented directly; say when a fix is being treated that way.

Before making changes:
- Explain what will be changed.
- Identify affected files.
- Describe how the result will be tested.

After making changes:
- Summarize created and modified files.
- Report test results.
- Mention remaining issues.

---

# 5. Graphics and Performance

The project targets Desktop and Web.

The current development machine uses an integrated AMD Renoir GPU.

Important performance considerations:
- Avoid excessive dynamic lighting.
- Limit the number of real-time shadow-casting lights.
- Optimize materials and shaders.
- Avoid unnecessarily dense geometry.
- Use LOD where appropriate.
- Optimize textures and imported models.
- Keep the scene scalable.

Desktop renderer:
- Forward+

Web renderer:
- Compatibility

Use shared gameplay logic whenever possible.

Do not sacrifice visual quality unnecessarily, but measure performance regularly.

---

# 6. Blender Integration

Blender is used for creating 3D assets.

Recommended workflow:

1. Create models in Blender.
2. Apply transforms.
3. Set appropriate origins and pivots.
4. Create materials.
5. Export to GLB.
6. Import into Godot.
7. Configure collisions and gameplay components in Godot.

Use GLB/glTF 2.0 as the preferred interchange format.

Keep models reasonably optimized.

For early prototypes, simple geometry is acceptable.

---

# 7. Godot Editor MCP

## Purpose

Godot Editor MCP connects OpenCode to the running Godot Editor.

It allows the AI agent to:
- Inspect project information.
- Inspect scenes and node trees.
- Create and modify scenes.
- Create and configure nodes.
- Edit scripts and resources.
- Run the game.
- Inspect runtime state.
- Debug problems.

## Current MCP Installation

Addon:

`addons/godot_mcp/`

Addon version:

`2026.11.04`

MCP package:

`godot-editor-mcp`

Python:

`3.13.18`

uv:

`0.13.13`

WebSocket bridge:

`ws://localhost:9080`

Godot executable environment variable:

`GODOT_MCP_GODOT_BIN`

Expected value:

`/home/user/app/Godot_v4.7.2-stable_linux.x86_64`

## Local OpenCode Config

`opencode.json` in the project root is a local, machine-specific config. It is
intentionally ignored by git because it contains an absolute project path.

Before starting any work:

1. Verify that `opencode.json` exists in the project root.
2. Verify that it defines `mcp.godot-mcp` with:
   - command: `uvx godot-editor-mcp`
   - `GODOT_MCP_PROJECT_DIR`: the absolute path to this project.
3. If the file is missing or its project path is wrong, recreate it from the
   project root:

   ```bash
   godot-editor-mcp config --client opencode \
     --project /home/user/games2026/tower-defense-v-3 \
     --write
   ```

   Alternatively, create it manually with the same `mcp.godot-mcp` entry.
4. Reconnect/restart the MCP server in OpenCode if the config changed, then run
   `godot_health_check`.

Do not commit `opencode.json`; every checkout must configure it locally.

## MCP Architecture

There are two separate connections:

1. OpenCode ↔ MCP Server (stdio).
2. Godot Addon ↔ MCP Server (WebSocket).

Both connections must work.

The MCP server acts as a bridge between OpenCode and the Godot Editor.

## MCP Technical Notes

### Object-typed properties use external resources

`godot_scene_edit_set_node_property` accepts a `res://` path for an
Object-typed property. It does **not** accept inline object JSON for resources.

Example: to give a `MeshInstance3D` a `BoxMesh`, first create the mesh resource
with `godot_resources_edit_create_resource` (type `BoxMesh`, properties such as
`size`), then set the node's `mesh` property to that `.tres` path. The extra
resource file is necessary; do not try to inline it through `set_node_property`.

### Running and stopping scenes

The `runtime` toolset provides:

- `godot_runtime_play_scene(scene_path=...)` — run a scene from the editor.
- `godot_runtime_stop_scene()` — stop the current play session.
- `godot_runtime_is_playing()` — confirm whether a play session is active.
- `godot_runtime_run_and_capture(...)` — headless run with captured output.

Enable the `runtime` toolset before using these tools.

### Runtime probe requirement

`godot_runtime_capture_game_screenshot` and live runtime inspection
(`godot_runtime_get_game_scene_tree`, `godot_runtime_read_property`,
`godot_runtime_get_game_output`, input/monitoring tools, etc.) require the
`MCPRuntimeProbe` autoload:

`addons/godot_mcp/mcp_runtime_probe.gd`

Without it, they fail with:

`PRECONDITION_FAILED: the godot_mcp runtime probe is not connected`

Do **not** add this autoload to `project.godot` without explicit user approval.
If a visual check is required without it, report the limitation and use
`godot_editor_capture_screenshot` (editor viewport) or an OS-level game-window
capture instead, without changing project files.

---

# 8. CRITICAL: MCP Connection Rules

## Only ONE MCP Bridge Server on Port 9080

This is extremely important.

Do not start multiple instances of `godot-editor-mcp`.

Both instances attempt to bind:

`127.0.0.1:9080`

If another process already owns the port, the server reports:

`[Errno 98] address already in use`

This can produce a confusing situation:

- Godot shows Connected.
- One MCP server has a working WebSocket connection.
- OpenCode starts another MCP server.
- The second server cannot bind port 9080.
- OpenCode reports BRIDGE_DISCONNECTED.

In this situation, Godot may be connected to the wrong MCP server.

## Correct Startup Sequence

1. Verify `opencode.json` exists and points at this project; recreate it if
   missing.
2. Open the Godot project.
3. Ensure Godot Editor MCP addon is enabled.
4. Start OpenCode from the project directory.
5. Let OpenCode start its configured MCP server.
6. Wait for the Godot addon to show Connected.
7. Run `godot_health_check`.
8. Verify `bridge_connected: true`.
9. Only then start editing scenes.

Do not manually run `godot-editor-mcp` if OpenCode already manages its own MCP server.

## Manual MCP Startup

Manual startup:

`godot-editor-mcp`

This command is useful for isolated diagnostics only.

When started manually, this instance owns port 9080.

Do not start another MCP server from OpenCode until the manual server has been stopped.

Stop a manually started server using Ctrl+C in its own terminal.

---

# 9. MCP Troubleshooting

## Check Port 9080

```bash
ss -ltnp | grep 9080
```

If empty:
- No process is currently listening on port 9080.

If occupied:
- Identify the PID.
- Identify the process.
- Determine which OpenCode session owns it.
- Do not terminate unknown processes.

## Check MCP Processes

```bash
ps aux | grep '[g]odot-editor-mcp'
```

## Check Godot Process

```bash
ps -eo pid,args | grep -i '[g]odot'
```

Verify that Godot is running with the correct project path.

## Check MCP Installation

```bash
godot-editor-mcp doctor --project /home/user/games2026/tower-defense-v-3
```

Note: a successful TCP port check does not necessarily mean that the editor heartbeat is working.

Always use `godot_health_check` for the actual connection status.

## Successful Connection

Expected health check:

```text
bridge_connected: true
editor_status: ready
bridge_bind_error: null
```

Expected server logs:

```text
server listening on 127.0.0.1:9080
bridge listening for the editor
connection open
bridge peer identity
```

The reported project path should be:

`/home/user/games2026/tower-defense-v-3/`

## BRIDGE_DISCONNECTED

If OpenCode reports:

`BRIDGE_DISCONNECTED`

Check:

1. Is Godot running?
2. Is the correct project open?
3. Is the addon enabled?
4. Does the Godot addon show Connected?
5. Is an MCP server listening on port 9080?
6. Is OpenCode using the same MCP server instance as Godot?

Do not repeatedly restart everything.

Diagnose the actual process and port ownership first.

## Important Process Safety

Never terminate all OpenCode processes.

The user may have multiple OpenCode sessions with active work.

Do not use:

```bash
killall opencode
pkill opencode
```

Do not kill unknown processes occupying port 9080.

Only stop a confirmed manually launched MCP server, and only after checking which session uses it.

---

# 10. MCP Toolsets

Enable only the toolsets required for the current task.

Main toolsets:

| Toolset | Purpose |
|---|---|
| core | Basic MCP operations |
| inspection | Read project and scene information |
| scene_edit | Create and modify scenes and nodes |
| scripts | Work with scripts |
| resources_edit | Modify resources |
| runtime | Run the game |
| project | Project configuration |
| debugger | Debugging |
| profiling | Performance analysis |
| export | Export builds |

For scene creation, enable:

`scene_edit`

Example:

`godot_enable_toolset("scene_edit")`

Use the actual tool schema available in the current MCP session.

Do not assume that a toolset is enabled simply because its tools appear in the tool catalog.

---

# 11. First MCP Smoke Test

Before modifying the project, verify the connection.

Run:

1. `godot_health_check`
2. `get_project_info`
3. `get_active_scene`
4. `list_scenes`

Expected project information:

- Name: TowerDefense-v3
- Godot version: 4.7.2
- Project path: correct Linux project directory

The project may have no active scene during early development. This is normal.

Only after the connection is confirmed should the agent enable `scene_edit` and create the first test scene.

---

# 12. AI Agent Behavior

The AI agent should behave as a careful development assistant.

Priorities:

1. Preserve existing work.
2. Keep the project structure understandable.
3. Make small, testable changes.
4. Use Godot MCP when it is available and appropriate.
5. Use direct file editing when it is more reliable or necessary.
6. Verify all important changes.
7. Report errors honestly.

Never claim that a scene was created, a game was launched or a test passed unless this was actually verified.

When MCP is disconnected:
- Do not attempt scene editing through MCP.
- Do not repeatedly invoke unavailable tools.
- Diagnose the connection first.
- Do not terminate the user's active OpenCode sessions.

The user prefers step-by-step collaboration.

When troubleshooting:
- Give one practical step at a time.
- Wait for the user's result.
- Avoid unnecessary changes.
- Explain commands before asking the user to run them.

---

# 13. Current Project Status

Current state:

- Godot 4.7.2 installed.
- Blender is part of the asset workflow.
- Godot Editor MCP addon installed.
- MCP server installed through uv.
- OpenCode configured.
- WebSocket bridge configured on port 9080.
- OpenSpec is initialized with `openspec/config.yaml`, `openspec/specs/` and
  `openspec/changes/archive/`.
- Active change: `feature-001-arena-scene-blockout`; all planning artifacts
  exist and `openspec validate --strict` passes. Implementation has not started.
- The OpenSpec backlog is `openspec/backlog.md`.
- Arena v0.1 design and task breakdown:
  `docs/ARENA_V0_1_DESIGN.md`.
- Root `README.md` documents setup, quick start and validation.
- Test scene exists at `res://scenes/test/TestScene.tscn`:
  - root `TestScene` (`Node3D`)
  - `TestCube` (`MeshInstance3D`, `BoxMesh` 2×2×2)
  - `Sun` (`DirectionalLight3D`)
  - `Camera` (`Camera3D`, current)
- No main scene is assigned in `project.godot`.
- No gameplay systems have been implemented.

The immediate next step is to apply
`feature-001-arena-scene-blockout` after the user reviews the planning
artifacts. Do not skip ahead to towers, waves, economy or complex combat unless
the user explicitly asks.

---

# 14. OpenSpec Workflow

This repository is intended to use OpenSpec for non-trivial work. If
`openspec/` does not exist yet, do not create the structure unless the user asks
to initialize OpenSpec; treat this section as the target workflow. Until then,
for non-trivial work ask whether to initialize OpenSpec or explicitly confirm a
non-OpenSpec path.

For non-trivial feature work, behavior changes, scene/architecture changes,
gameplay/data changes, or multi-file work:

- Start from the live repository state.
- Inspect `openspec/config.yaml` first when it exists.
- Check active OpenSpec changes and specs when they exist.
- Before a large or multi-file change, propose a short plan and get the user's
  go-ahead before implementing.
- Create or update OpenSpec proposal/design/tasks/spec artifacts before
  implementation when the scope is not already explicitly approved.
- When a feature is promoted into an active change, immediately create or
  switch to its branch before any implementation. Do not implement an active
  feature on `master`.
- After preparing OpenSpec artifacts, explicitly tell the user that the spec is
  ready before starting implementation.
- Keep code and scene changes aligned with the accepted OpenSpec tasks.
- Update docs/checklists together with behavior changes when the project
  already tracks the feature in docs.
- Run the OpenSpec workflow steps through the project's OpenSpec skills —
  `openspec-sync-specs` to sync delta specs into the main specs and
  `openspec-archive-change` to archive a completed change. Do not sync or
  archive by hand with file edits or ad-hoc CLI calls: the skills carry the
  merge rules, validation steps, and archive bookkeeping.
- Before archiving a change, report any unchecked tasks in its `tasks.md` and
  wait for the user's go-ahead. Do not pass `--yes` to silence the CLI's
  incomplete-task warning: a warning printed by the CLI is not a report the
  user has seen.

If the user asks to bypass or violates the OpenSpec methodology, say so
explicitly and get clear confirmation before continuing outside the OpenSpec
flow.

Small obvious fixes may be implemented directly when they do not change product
scope, public behavior, data contracts, architecture, or the main scene. Mention
when a fix is being treated as small and outside a formal OpenSpec change.

### Research Changes

A `research-XXX` change runs on its own loop:

- `tasks.md` is the **read checklist**, and `design.md` fixes the required
  sections of `output.md` **before** the read starts.
- Every option in a comparison matrix gets a verdict — `recommend`, `skip`, or
  `needs more research` — and an option without a verdict counts as not
  investigated.
- Evidence standard: every claim about current behavior cites a file and the
  scene, node, script, resource, or function that proves it.
- Close it with `openspec validate <change> --strict`, report every unchecked
  task and wait for the go-ahead, then `openspec archive <change> --skip-specs`.
  A research change declares `skip_specs: true`, so it has no delta specs and
  the `openspec-sync-specs` step does not apply.
- **Archiving is not a task**, and a check deferred to a backlog leaves the
  checklist — it is ticked or dropped to a plain bullet, never left open.

### Final Feature Summary

After the final commit that contains the synced and archived spec, report:

- the current branch name;
- a 4–5 sentence summary in English describing what the feature does for the
  user.

Keep this English recap in the chat reply, not in a repository file.

---

# 15. Backlog and Numbering

Five independent pools, each with its own backlog and archive. Check the pool
files before assigning a number.

| Pool | Use for | Backlog | Archive |
| --- | --- | --- | --- |
| `feature-XXX` | Product features and any user-visible behavior change | `openspec/backlog.md` | `openspec/feature-history.md` |
| `fix-XXX` | Documented bug fixes | `openspec/backlog.md` (Fixes section) | `openspec/feature-history.md` (Fix History section) |
| `verify-XXX` | Automated verification scenes/scripts with explicit assertions | `openspec/backlog.md` | — |
| `refactor-XXX` | Internal code hygiene with no user-visible behavior change | `openspec/refactor-backlog.md` | `openspec/refactor-history.md` |
| `research-XXX` | Investigation output with no code change | `openspec/research-backlog.md` | `openspec/research-history.md` |

Format:

`<pool>-<3 digits>-<area>-<short-action>`

Examples:

- `feature-099-arena-camera-lighting`
- `fix-001-camera-clipping`
- `verify-001-test-scene-smoke`
- `refactor-001-scene-bootstrap`
- `research-001-tower-targeting-options`

Rules:

- New backlog candidates start unnumbered. A milestone design document may
  reserve a planned ID for sequencing; the reservation is provisional until the
  change is promoted. If no ID is reserved, promotion assigns the lowest unused
  number in that pool.
- Use the same numbered name for the OpenSpec change directory and the git
  branch when possible.
- Mark the promoted row as `In Progress` in the pool's backlog file.
- Completed entries keep their numbers permanently in the pool's history file;
  do not reuse a number.
- Cancelled or deferred candidates return to the unnumbered pool and do not
  reserve a number.
- Hybrid rule: a change that exposes any user-visible behavior change belongs
  under `feature-XXX`, even when it also cleans up code. A `refactor-XXX` change
  must leave observable behavior unchanged.

Artifacts: `proposal.md`, `design.md`, `tasks.md`, and
`specs/<capability>/spec.md` when applicable. `refactor-XXX` and `research-XXX`
omit `specs/` (no behavior change). `research-XXX` writes its findings to
`output.md`, and its `design.md` describes the investigation method.

### Archive Bookkeeping

Archiving is not finished when the change directory moves. In the same commit:

- The row leaves the backlog of its pool: a `feature-XXX` row is deleted from
  `openspec/backlog.md`, a `fix-XXX` row from that file's Fixes section, a
  `refactor-XXX` row from `openspec/refactor-backlog.md`, and a `research-XXX`
  row from `openspec/research-backlog.md`.
- The number lands in the history file of its pool —
  `openspec/feature-history.md` (Completed Features, and Fix History for fixes),
  `openspec/refactor-history.md`, `openspec/research-history.md` — and the
  history row states the **result** (what was recommended and why), not the
  question that was asked.
- Every follow-up the change surfaced is filed in the pool that owns it:
  user-visible work in `openspec/backlog.md`, internal work in
  `openspec/refactor-backlog.md`, verification scripts in the Verification
  Scripts section. A research change writes no code, so its follow-ups are the
  deliverable it hands on.
- Numbers are never reused; a finished number stays in its history file forever.

---

# 16. Git and Commit Messages

Never commit without the user's explicit go-ahead. Prepare the change, show the
diff summary and the proposed message, and ask a question that can be answered
with a yes or a correction. Do not stage and commit silently, even when the
change is small or was already discussed.

### Commit Checkpoints

Stop and use the same approval flow at these checkpoints:

1. After the feature planning documentation is created
   (`proposal.md`, delta specs, `design.md`, `tasks.md`, and backlog status).
2. After implementation or a meaningful implementation stage is complete and
   verified.
3. After spec synchronization and archive bookkeeping are complete.

At each checkpoint:

- report a brief result and the verification evidence;
- propose one commit message;
- wait for the user's explicit approval;
- only after approval, stage the files belonging to that checkpoint and commit
  them.

Do not bundle multiple checkpoints into one commit unless the user explicitly
asks. The final commit MUST contain the synchronized spec, archived change, and
the related backlog/history bookkeeping. After that final commit, report the
branch name and the 4–5 sentence English feature summary described in section
14.

Use product or code-area scopes in commit messages, not workflow/tooling scopes
that apply to the whole project.

- Prefer scopes such as `arena`, `camera`, `lighting`, `environment`, `enemies`,
  `towers`, `ui`, `assets`, `scenes`, `scripts`, `mcp`, `docs`.
- Do not use `openspec` as the scope merely because the change edits OpenSpec
  artifacts; this project uses OpenSpec throughout, so that scope adds little
  signal.
- Start the commit subject after the colon with a capital letter.
- Write commit messages in English.
- Use the same numbered name for the branch and the OpenSpec change when
  possible.
- When starting a new feature, switch branches immediately: create the branch
  with `git switch -c <change-name>` if it does not exist, otherwise
  `git switch <change-name>`. Do not implement an active feature on `master`.

Examples:

- `feat(arena): Add camera and directional light to test scene`
- `fix(camera): Correct clipping on test cube`
- `docs(arena): Propose feature-099 arena camera lighting`

### Repository Reports

There is currently no repository report script. If the user asks for a period
report of merged numbered changes, derive it from git history and archived
OpenSpec changes, state that it was prepared manually, and do not invent a
script path. If a report script is added later, use it and review generated
descriptions before committing.

---

# 17. Token Economy

Spend tokens deliberately.

- Prefer targeted reads over broad repository scans; read only the files
  relevant to the current task.
- Use `rg`, `find`, `sed`, and exact file paths to inspect only the smallest
  useful set of files. If `rg` is unavailable, fall back to `grep -rn`.
- Do not re-read large files or generated files unless needed.
- Avoid inspecting `.godot/`, import caches, build/export output, large lock
  files, binary `.blend` files, and large textures or models unless there is a
  specific reason.
- Never read `openspec/backlog.md` or a history file end to end when they are
  large; locate the relevant row with a targeted search and read only that line.
- Summarize findings briefly before editing.
- Keep plans short unless the user asks for a detailed plan or the scope is
  ambiguous.
- Work in small, reviewable slices and report only the useful evidence.
- Avoid dumping long command output into chat; summarize the important lines.
- For broad multi-file exploration, delegate to the `explore` subagent with a
  focused brief instead of fanning out reads.
- Keep responses concise: state the outcome and the evidence, not a narration of
  every step taken.

For commands with potentially large output, ask the user to run them and paste
the result when that is more token-efficient or when the sandbox is likely to
distort the result. This especially applies to full exports, full test suites,
verbose logs, and long OpenSpec validation output.

When asking the user to run a command, provide the exact command and say what
result is needed.

---

# 18. Validation Commands

Preferred checks, using the configured Godot binary:

- MCP connection and editor readiness:
  - `godot_health_check`
  - `get_project_info`
  - `get_active_scene`
  - `list_scenes`
- Scene structure:
  - `get_scene_tree`
  - `get_node_properties` / `get_node_property`
- Project boot and import smoke check:
  - `"$GODOT_MCP_GODOT_BIN" --headless --path . --quit`
- GDScript parse check for a changed script:
  - `"$GODOT_MCP_GODOT_BIN" --headless --path . --check-only --script res://path/to/script.gd`
- Manual scene run:
  - `godot_runtime_play_scene(scene_path="res://…")`
  - `godot_runtime_stop_scene()`

Notes:

- Run only the checks relevant to the change; skip suites that cover untouched
  areas.
- There are no npm/Node validation commands in this project. Do not copy npm,
  Prisma, or Next.js commands from other repositories.
- For visual checks, `godot_editor_capture_screenshot` verifies the editor
  viewport. `godot_runtime_capture_game_screenshot` and live runtime inspection
  require `MCPRuntimeProbe`; do not add that autoload without explicit approval.
  If the probe is unavailable, report the limitation and use an OS-level
  game-window capture without changing project files.
- For full export builds or browser validation, ask the user to run them and
  paste the result instead of claiming they passed.
- Never claim a scene was created, a game was launched, or a test passed unless
  this was actually verified.

---

# 19. Repository Safety

- Preserve user changes in the working tree.
- Keep changes scoped to the requested capability.
- Do not refactor unrelated code, scenes, or resources, even where the
  surrounding content would look cleaner.
- Do not create documentation unless it is requested or the OpenSpec workflow
  already requires it.
- Avoid new dependencies, addons, or imported assets unless they clearly reduce
  implementation risk or match the existing project direction.
- Do not run destructive git commands such as `git reset --hard`,
  `git clean -fd`, or `git checkout --` unless explicitly requested.
- Do not overwrite existing scenes, scripts, or resources without reading their
  contents first.
- Do not edit generated `.godot/` cache files, import artifacts, or export output
  by hand.
- Do not modify `project.godot`, the MCP config, autoloads, input map, or export
  presets without explicit approval. Explain the consequence first.
- Do not put machine-specific paths in game scenes, resources, scripts or
  project settings. The project must remain portable between Linux and Windows;
  local tooling config such as the git-ignored `opencode.json` is exempt.
- Do not terminate OpenCode, Godot, or MCP processes unless the user explicitly
  approves the specific process.

### Godot Project Integrity

- Treat `project.godot` and existing scenes/resources as user work.
- Save only the files intended by the task; do not save unrelated open scenes.
- Use MCP undo/checkpoints where appropriate, but do not rely on them as a
  substitute for inspecting the result.
- Do not assign or change the main scene unless the task asks for it.

---

# 20. Final Rule

**Always preserve the user's work and the existing project state.**

Before restarting services, stopping processes, overwriting files or changing
project settings, inspect the current state and explain the consequences.

The goal is not merely to make the MCP connection work once, but to maintain a
predictable and repeatable development workflow.