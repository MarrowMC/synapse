# How Synapse works

```text
 Minecraft + Synapse mod (Echo UI + Builder)        synapsed
 /synapses, [J] Studio, hold [R]  -- dev_emit --->  GET /dev-events (200 ms)
                                                    |-- hex transcribe <wav>
                                                    |-- coding agent (stdin) or MCP
                                                    |-- marrow dev --json (--dev)
 Echo Studio UI + HUD sync  <--- POST /config ----  thread, status, stage, reply sync
 chat + /synapses_exec      <--- POST /act -------  local_msg, cmd (stages & builds)
```

All communication stays on `127.0.0.1` through Marrow's built-in control server (`<game>/.marrow/control.json`). The mod opens no socket, reads no file, and never polls.

## Mod layout (`pack/mods/synapse` + `pack/mods/echo`)

| File | Role |
| --- | --- |
| `command.blood` | `/synapses` parser (`/synapse`, `/syn` aliases kept; `/ai` removed) and wire tags |
| `threads.blood` | Client multi-thread deck, auto-titling, transcript history, and `POST /config` sync |
| `stages.blood` | Isolated 48x32x48 sky-grid workspace cubes (`lab`, `grass`, `studio`, `night`, `arena`, `void`) |
| `builder.blood` | Dedicated mega-structure engine: 8 presets, Echo Blueprint previews, declarative spec DSL, chunked tick-paced `WorldWrite` queue, rotation, and undo |
| `preview.blood` | Client-side 3D miniature voxelizer feeding Marrow's `Gpu.block_scene_upsert` and `Ui.block_scene` for live rotating Builder previews |
| `hud.blood` | Minimalist Echo HUD telemetry strip (`Widget`, `HudProfile`, `Signal`) and shared UI drawing primitives |
| `studio_ui.blood` | Echo-powered right-docked spatial Workbench (`Panel`, `Insets`, `Blueprint`, `Ui.block_scene`, `Ui.item`) |
| `lib.blood` | Marrow hooks, push-to-talk state machine, client/server `Net` bridge, and `/synapses_exec` server dispatch |

### Mod to companion (`Core.dev_emit`)

| Tag | Payload |
| --- | --- |
| 1 prompt | `<thread_id>\|<UTF-8 text>` |
| 2 cancel | |
| 3 status | |
| 4 voice | 48 kHz mono little-endian `i16`. An empty payload starts a recording |
| 5 voice end | |
| 6 thread new | `<thread_id>\|<title>` |
| 7 thread switch | `<thread_id>` |
| 8 stage op | `stage_new\|stage_tp\|stage_reset\|stage_clear\|stage_env\|...` |
| 9 build op | `build_preset\|build_spec\|build_undo\|...` |

### Dedicated Builder and Workspace Stages

- Each workspace stage sits on a deterministic sky grid at `Y=128`, spaced 128 blocks apart along `+X` (`X = 1000 + (id - 1) * 128`). Stages never touch existing terrain or collide with each other.
- The server-side `BuildEngine` runs inside `on_server_tick` with a strict per-tick budget (`BUILD_BOXES_PER_TICK = 6`, `BUILD_BLOCKS_PER_TICK = 4096`), using `WorldWrite.fill_box` for solid volumes and batched `WorldWrite.set_blocks` for curved geometry (cylinders, domes, arches) so multi-thousand-block structures construct smoothly without frame-time stalls.
- Both players (via Studio UI or `/synapses build`) and MCP agents (via `build_structure` -> `/synapses_exec`) execute through the same `BuildEngine` and share the same undo record.

## Companion (`companion/`)

| File | Role |
| --- | --- |
| `threads.blood` | Multi-thread conversation store and per-thread session state |
| `stages.blood` | Workspace stage registry and scene environment commands |
| `builder.blood` | JSON build primitive validator and declarative spec compiler |
| `job.blood` | Pure job state machine (`Idle`, `Hearing`, `Working`) |
| `agent.blood` | Agent CLI invocation, prompt framing, and output sanitization |
| `child.blood` | Non-blocking child process runner |
| `game.blood` | Marrow control server client (`/dev-events`, `/act`, `/config`) and WAV writer |
| `mcp.blood` | JSON-RPC 2.0 MCP server and MCP Events (`player.prompt`) |
| `main.blood` | CLI options and main loop |
