# How Synapse works

```text
 Minecraft + Synapse mod (Echo UI + Builder)        one synapsed per agent
 right-click NPC, /synapses, [J], [R] --dev_emit->  GET /dev-events (200 ms)
                                                    |-- hex transcribe <wav>
                                                    |-- coding agent (stdin) or MCP
                                                    |-- marrow dev --json (--dev)
 NPCs, Studio and HUD       <--- POST /config ----  presence, threads, status, stages, replies
 chat + /synapses_exec      <--- POST /act -------  local_msg, cmd (stages & builds)
```

The companion talks to Marrow's control server on `127.0.0.1` using `<game>/.marrow/control.json`. The mod opens no sockets or files. The configured coding agent controls its own network access and file permissions.

## One NPC for each listener

1. A command-line companion joins when it finds the game. An MCP companion first waits for `reply`, `wait_for_player` or a `player.prompt` subscription. Discovery alone creates no NPC.
2. The companion takes a nonblocking OS lock on one of eight `.marrow/synapse-N.lock` files. It writes `pid|name|pulse` to `synapse.agent.N` every four seconds. The lock lasts until the process closes the descriptor or exits. The file may remain.
3. The client and integrated server read the same config in separate state domains. A changed pulse renews the slot for 12 seconds. Clearing it disconnects immediately. Re-reading a stale value cannot renew it. The client keeps a thread deck and a draft per listener. A replacement process gets a fresh deck.
4. The server spawns a named vanilla mannequin in open space. It checks distance and facing twice per second and on registration changes. It moves the NPC when the player travels more than eight blocks. A mod-scoped marker distinguishes an orphan reloaded with a chunk from a player-made mannequin, even one with the same name.
   With the orb look the body is an invisible `minecraft:interaction` entity with the same placement, marker and ownership checks. The client finds it by its name tag and draws the orb there each frame with `Gpu.light_draw`. `OrbState.step` picks the state from the agent's status, replies and the microphone. Only the owner sees orbs; other players on the LAN see the name tag.
5. The server checks the interacting player's UUID and the tracked entity before sending `talk|slot|pid` to the owner. The client checks the slot still belongs to that process before opening Studio. No player text or audio travels in this packet.
6. `synapse.<pid>.tp` / `synapse.<pid>.t.<n>` (paginated thread lists, including synced T3 Code threads), `.reply` and `.status` update each listener's conversation independently. Replies also use `POST /act` with `local_msg` for local chat. Client busy-mode (`queue` vs `interrupt`) and look (`npc` vs `orb`) preferences persist in `config/synapse.bcfg`. The client sends `look|<value>` to the integrated server, which accepts it only from the owner. Stages and builds belong to the shared world.

## Mod layout (`pack/mods/synapse` + `pack/mods/echo`)

| File | Role |
| --- | --- |
| `command.blood` | `/synapses` parser, agent addresses and message kinds |
| `agents.blood` | Presence expiry, agent selection and per-agent Studio state |
| `npc.blood` | Body spawn (mannequin or orb anchor), follow, ownership checks and removal |
| `orb.blood` | `AgentLook` setting, orb state machine, motion, lights and crosshair targeting |
| `threads.blood` | Client multi-thread deck, auto-titling, transcript history, and `POST /config` sync |
| `stages.blood` | Isolated 48x32x48 sky-grid workspace cubes (`lab`, `grass`, `studio`, `night`, `arena`, `void`) |
| `builder.blood` | Dedicated mega-structure engine: 8 presets, Echo Blueprint previews, declarative spec DSL, chunked tick-paced `WorldWrite` queue, rotation, and undo |
| `hud.blood` | Minimalist Marrow Design Bible live activity plate (`Widget`, `HudProfile`, `Signal`, hidden when idle) and shared deepslate primitives |
| `studio_ui.blood` | Tactile neutral-deepslate Synapse panel (`Panel`, `Insets`, `Blueprint`, `Ui.item`) with scrollable thread chat, Stages, and Build tabs |
| `talk.blood` | Push-to-talk and double-tap `R` hands-free state machine (`Talk`, `TalkDo`) |
| `lib.blood` | Marrow hooks, persisted busy-mode config sync and client/server `Net` bridge |
| `server.blood` | Server execution of stage and build operations |

### Mod to companion (`Core.dev_emit`)

The Marrow event tag is the addressed companion's process ID. Byte zero of the payload is the message kind below. Each companion filters by mod and tag on `GET /dev-events` and checks the returned tag again before decoding. The game pins the recipient and thread when the talk key goes down. The companion keeps that thread through transcription, work and reply.

| Kind | Remaining bytes |
| --- | --- |
| 1 prompt | `<thread_id>\|<UTF-8 text>` |
| 2 cancel | |
| 3 status | |
| 4 voice | 48 kHz mono little-endian `i16`. An empty payload starts a recording |
| 5 voice end | Original `<thread_id>` in decimal ASCII |
| 6 thread new | `<thread_id>\|<title>` |
| 7 thread switch | `<thread_id>` |
| 8 stage op | `stage_new\|stage_tp\|stage_reset\|stage_clear\|stage_env\|...` |
| 9 build op | `build_preset\|build_spec\|build_undo\|...` |
| 10 config | `busy_mode\|queue` or `busy_mode\|interrupt` |

### Dedicated Builder and Workspace Stages

- Each workspace stage sits on a deterministic sky grid at `Y=128`, spaced 128 blocks apart along `+X` (`X = 1000 + (id - 1) * 128`). Stages never touch existing terrain or collide with each other.
- The server-side `BuildEngine` runs inside `on_server_tick` with a strict per-tick budget (`BUILD_BOXES_PER_TICK = 6`, `BUILD_BLOCKS_PER_TICK = 4096`), using `WorldWrite.fill_box` for solid volumes and batched `WorldWrite.set_blocks` for curved geometry (cylinders, domes, arches) so multi-thousand-block structures construct smoothly without frame-time stalls.
- Both players (via Studio UI or `/synapses build`) and MCP agents (via `build_structure` -> `/synapses_exec`) execute through the same `BuildEngine` and share the same undo record.

## Companion (`companion/`)

| File | Role |
| --- | --- |
| `presence.blood` | NPC name validation and exclusive slot locks |
| `threads.blood` | Thread titles, external T3 Code thread IDs, paginated config sync, reply sequence and recent CLI exchanges |
| `t3.blood` | Read-only local T3 Code thread discovery from `statev2.sqlite` |
| `stages.blood` | Workspace stage registry and scene environment commands |
| `builder.blood` | JSON build primitive validator and declarative spec compiler |
| `job.blood` | Pure job state machine with FIFO `Queue` and `Interrupt`/steer modes (`JobQueue`, `BusyMode`) |
| `agent.blood` | Agent CLI invocation, prompt framing, and output sanitization |
| `child.blood` | Non-blocking child process runner |
| `game.blood` | Marrow control server client (`/dev-events`, `/act`, `/config`) and O(1)-memory streaming `WavRecorder` (unlimited recording length) |
| `mcp.blood` | JSON-RPC 2.0 MCP server and MCP Events (`player.prompt`) |
| `options.blood` | CLI flag parser and `config/synapse.bcfg` busy-mode loader |
| `main.blood` | Companion event loop, voice streaming, and MCP dispatch |

An MCP agent stays in its own session. The event and the wait tool include the NPC name, mod folder, thread and stage. A launched command runs in the mod folder and receives its own thread history and current request on stdin. Provider-wide resume flags could attach to another agent's last session in that folder.
