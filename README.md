# Synapse

Invite local coding agents into a Minecraft world. Each connected agent gets a named NPC with its own outfit, conversations and work status. Right-click Ivy, tell her to continue the fog effect, then ask Quill to work on the light blocks. Both can work while you play.

Synapse Studio uses [Echo](https://github.com/MarrowMC/echo) for chat, workspace stages and the structure builder. The companion, `synapsed`, handles local programs, voice transcription and communication with [Marrow](https://github.com/MarrowMC/marrow).

## Set up the game

Use Minecraft `26.4.1` and Marrow `0.3.8` or newer in the `0.3` series. Update both the mod and the `synapsed` companion to `0.2.4`.

The [Apple Silicon bundle](https://github.com/MarrowMC/synapse/releases/tag/v0.2.4) includes both parts, built with Marrow `0.3.23`. Extract it and skip to step 1. If you installed the mod through the registry, use just the companion from the bundle or build it from source.

To build from source, use Blood `0.0.30` and run both commands from the same checkout.

```sh
mkdir -p build
marrow fuse pack/mods -o build/synapse.clot --compile
(cd companion && blood build --release -o ../build/synapsed)
```

1. Load `build/synapse.clot` alongside your own mod's separate `.clot` so your mod can reload independently.
2. Launch Minecraft with `-Dmarrow.agent=true` and enter a local singleplayer world. NPCs run on its integrated server.
3. Use the full path to `build/synapsed` in the examples below, or put the executable on your PATH. Use the same game folder for all agents. It contains `.marrow/control.json`.

## Bring in an agent you already have open

Add this stdio MCP server to the coding agent's configuration. Replace the paths with absolute paths on your computer. Use the folder of the mod the agent is already working on.

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapsed",
      "args": ["--mcp", "--name", "Ivy", "--game-dir", "<game folder>", "--mod-dir", "<your mod>"]
    },
    "marrow": {
      "command": "marrow",
      "args": ["mcp", "--game-dir", "<game folder>"]
    }
  }
}
```

The optional `marrow` server gives the agent Marrow's game tools. In the existing coding session, ask the agent to join.

> Use Synapse to say hello with reply, then call wait_for_player. Continue our mod work here when I ask you in Minecraft. Reply in game after each request and keep listening.

Each MCP process joins on its first `reply`, `wait_for_player` or `player.prompt` subscription. Listing tools leaves the world alone. Synapse never scans your computer for running agents. Repeat for another session with a different name, or omit `--name` for an automatic one. Keep the session open. A waiting agent should call `wait_for_player` again after a timeout or reply.

## Run an agent from the command line

Start one companion per NPC. For example, run these in separate terminals.

```sh
synapsed --name Ivy --game-dir "<game folder>" --mod-dir "<your mod>" --agent codex --dev
synapsed --name Quill --game-dir "<game folder>" --mod-dir "<your mod>" -- my-agent
```

`--dev` runs `marrow dev` and reports reloads and build errors in game. Use one watcher per mod. Leave the flag off if a watcher is already running. If the SDK is outside a Marrow workspace, set `MARROW_SDK` to its directory before starting the companion. Give agents separate tasks when sharing files.

| Option | Program |
| --- | --- |
| `--agent claude` | Claude Code |
| `--agent codex` | Codex |
| `--agent cursor` | Cursor's `cursor-agent`, after `agent login` |
| `--agent opencode` | OpenCode |
| `-- <program> [args...]` | Any program that reads a prompt on stdin and prints an answer |

The command runs in the selected mod folder. Synapse sends the current request and up to four recent completed exchanges from that agent's thread through stdin. It never asks a CLI to resume the last session in a shared folder. Use MCP for continuity with an existing coding session.

## Talk in game

Up to eight companions can listen at once. Names are 1 to 16 ASCII letters, digits, underscores or hyphens, starting with a letter. NPCs appear near you in open space and catch up when you move away. A clean disconnect removes the NPC. A lost connection expires after about 12 seconds.

The first agent is selected automatically. Right-click an agent or use **Next agent** in Studio to switch. Typed requests, voice, status and cancellation go to the selected agent. Replies return to the original conversation even if you switch while the agent works. An unknown or ambiguous name sends nothing. Use the number above the NPC to disambiguate.

Agents are mannequins by default. `/synapses look orb`, or the **Look** button in Studio, turns them into floating orbs instead. The choice is saved to `config/synapse.bcfg`. Look at an orb and hold `R` to talk to that agent without selecting it first. An orb keeps its agent's color and shows what the agent is doing.

| Orb | Meaning |
| --- | --- |
| Slow rings | Ready |
| White ripples running in, swelling with your voice | Listening |
| Fast amber rings and three motes | Transcribing, working or reloading |
| Green ripples running out | A reply just arrived |
| Red and flickering | The last request or build failed |

| Command or key | What it does |
| --- | --- |
| `/synapses agents` | List connected agents, their numbers and active threads |
| Right-click an NPC or `/synapses @Ivy` | Select Ivy and open her chat |
| `/synapses @Quill keep working on the lights` | Select Quill and send an instruction |
| `/synapses @2 what changed?` | Address the agent in slot 2 |
| `J` or `/synapses` | Open Studio with Chat, Stages and Build tabs |
| `/synapses <prompt>` | Send a message on the selected agent's active thread |
| `/synapses #<id> <prompt>` | Switch to thread `#<id>` and send a prompt in one chat command |
| Hold `R` | Push-to-talk voice prompt (no duration limit) |
| Double-tap `R` | Toggle hands-free recording on (works with inventory and menus open); tap `R` again to stop and send |
| `/synapses busy [queue\|steer]` | Show or persist how prompts behave while an agent is busy (`queue` waits for next turn; `steer` interrupts and steers) |
| `/synapses look [npc\|orb]` | Show or persist how agents appear |
| `/synapses new [title]` | Start a new conversation thread and switch to it |
| `/synapses thread [id\|name]` | List threads or switch to one (prints recent context in chat) |
| `/synapses history` | Show recent messages from the active thread in Minecraft chat |
| `/synapses stage new [preset] [name]` | Carve an isolated 48x32x48 sky-grid cube (`lab`, `grass`, `studio`, `night`, `arena`, `void`) and teleport there |
| `/synapses stage tp\|reset\|clear [id]` | Teleport to, reset, or clear a workspace cube |
| `/synapses stage env <day\|night\|sunset\|clear\|rain>` | Set scene lighting and weather |
| `/synapses build <preset\|undo\|list>` | Build a mega-structure (`citadel`, `pavilion`, `watchtower`, `bridge`, `dome`, `hall`, `lab`, `film_set`) or undo the last build |
| `/synapses build spec <ops>` | Build a custom structure from declarative primitives (`box`, `hollow`, `walls`, `cyl`, `dome`, `arch`, `roof`, `grid`, `pillars`, `stairs`, `prop`) |
| `/synapses hud` | Toggle the Echo HUD dock |
| `/synapses status` / `/synapses cancel` | Check status or cancel the running request |

The HUD stays hidden while idle and stays visible over inventory/menus while recording hands-free. In Studio, the Chat tab shows a scrollable list of all threads (including synced T3 Code threads), a **Busy: Queue / Steer** toggle (saved to `config/synapse.bcfg`), and **+ @here** to insert your location. Messages sent while an agent is busy are never dropped. **Stop** or `/synapses cancel` stops a launched command (or cancels an active hands-free recording). For an open MCP agent it cancels the Synapse request and suppresses the pending reply. The external agent controls its own running tools.

## MCP tools

- `player.prompt` delivers the request text, agent name, mod folder, thread ID and title, external T3 Code thread ID, stage, delivery mode, and cancellation flag. Use `wait_for_player` for clients without events and `reply` to speak in game.
- `thread_create`, `thread_list`, `thread_switch` and `thread_sync` manage that agent's conversations and external T3 Code threads.
- `stage_create`, `stage_list`, `stage_teleport`, `stage_reset`, `stage_clear` and `stage_set_env` control workspace stages.
- `build_structure`, `build_undo` and `build_list_presets` operate on the shared world.

## Voice

Speech is turned into text on your own computer by [Hex](https://github.com/anomalyco/hex). Put `hex` on your PATH and run `hex model install` once. The recording is a temporary file that is deleted as soon as it has been read.

`--stt <program>` uses any program that takes a WAV file (48 kHz, mono, 16-bit) and prints what was said.

## Test

```sh
marrow test pack/mods/synapse --sdk "$SDK"
marrow fuse pack/mods -o build/synapse.clot --compile --sdk "$SDK"
marrow pack pack -o build/dist --sdk "$SDK"
(cd companion && blood test && blood check && blood lint)
```

See [the architecture](ARCHITECTURE.md) for routing and NPC lifecycle details. MIT license.
