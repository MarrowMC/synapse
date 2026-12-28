# Synapse

Talk to your coding agent from inside Minecraft, manage multiple conversation threads, spin up isolated sky-grid workspace cubes for scenes and sets, and build large structures with a dedicated mega-builder module.

Press `J` or type `/synapses` to open **Synapse Studio** (built on [Echo](https://github.com/MarrowMC/echo)), type `/synapses make the fog warmer`, or hold `R` and say it. Your agent edits your [Marrow](https://github.com/MarrowMC/marrow) mod, builds sets or structures in-world, reloads live, and answers in both chat and the Studio thread feed.

It is two small parts:

- **The mod** (`pack/mods/synapse` + bundled `pack/mods/echo`): `/synapses` command, Echo Studio UI and live HUD dock, push-to-talk voice, sky-grid workspace stages, and the chunked mega-structure builder. When idle with keys up, client ticks stay zero-allocation.
- **`synapsed`** (`companion/`): runs beside the game, manages per-thread agent conversations, transcribes voice locally, runs `marrow dev`, syncs state to the Studio UI, and serves MCP tools and MCP Events (`player.prompt`).

## Set up

You need Minecraft `26.4.1` with Marrow `0.3.8` or newer, and Blood `0.0.25`.

```sh
marrow fuse pack/mods -o synapse.clot --compile
cd companion && blood build --release -o synapsed
```

1. Add `synapse.clot` to the game **next to** your own mod's `.clot`. Do not fuse the two into one pack: mods fused together only reload together.
2. Start the game with `-Dmarrow.agent=true`.
3. Start the companion:

```sh
synapsed --agent claude --game-dir <game folder> --mod-dir <your mod> --dev
```

`--dev` also runs `marrow dev` on your mod, so saves reload and build errors show up in chat. Leave it out if you already run `marrow dev` yourself.

## In the game

The primary command is `/synapses`. `/synapse` and `/syn` remain as aliases; `/ai` has been removed.

| Command or key | What it does |
| --- | --- |
| `J` or `/synapses` | Open Synapse Studio (Chat, Stages, and Builder tabs plus Thread rail) |
| `/synapses <prompt>` | Chat with your agent on the active thread (echoed with thread tag) |
| `/synapses #<id> <prompt>` | Switch to thread `#<id>` and send a prompt in one chat command |
| Hold `R` | Push-to-talk voice prompt, up to a minute |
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

## Echo UI and HUD

Synapse follows Marrow's Design Bible (neutral achromatic deepslate `#222222`, recessed wells `#141414`, bone ink `#f2f2ef`, one Marrow crimson primary CTA `#b81d34`, top-left light bevels, and zero screen dimming) using Echo's `Panel`, `Insets`, `Widget`, `HudProfile`, `Signal`, and `Blueprint` APIs:

- **Quiet Live HUD Plate:** stays completely invisible when idle so Minecraft leads, and appears only while listening, working, reloading, or placing a mega-structure.
- **Tactile Deepslate Panel (`J` or `/synapses`):** Stone Tab Strip (`Chat`, `Stages`, `Build`) above an unbroken raised deepslate panel with zero backdrop dimming. Chat in-panel or directly in Minecraft chat (`/synapses <prompt>`, `/synapses #2 <prompt>`, `/synapses history`) with full thread syncing, one-click `@here` coordinates, 6 workspace cube presets, and 8 mega-structures with native recessed Minecraft material slots.

## Any agent

| | |
| --- | --- |
| `--agent claude` | Claude Code |
| `--agent codex` | Codex |
| `--agent cursor` | Cursor's `cursor-agent`, after `agent login` |
| `--agent opencode` | OpenCode |
| `-- <program> [args...]` | Any program that reads a prompt on stdin and prints an answer |

Each thread tracks its own conversation state: creating a new thread starts a fresh agent conversation instead of continuing the previous one.

### Or the agent you already have open (MCP)

Add Synapse to any agent that knows MCP, in place of step 3:

```json
{
  "mcpServers": {
    "synapse": {
      "command": "synapsed",
      "args": ["--mcp", "--game-dir", "<game folder>", "--mod-dir", "<your mod>", "--dev"]
    },
    "marrow": { "command": "marrow", "args": ["mcp", "--game-dir", "<game folder>"] }
  }
}
```

Synapse's MCP server exposes:

- **Player input:** `player.prompt` event (with `thread_id`, `thread_title`, and `stage`), `wait_for_player`, and `reply`
- **Threads:** `thread_create`, `thread_list`, `thread_switch`
- **Workspace stages and sets:** `stage_create`, `stage_list`, `stage_teleport`, `stage_reset`, `stage_clear`, `stage_set_env`
- **Dedicated mega-builder:** `build_structure` (presets or custom declarative `ops` array), `build_undo`, `build_list_presets`

## Voice

Speech is turned into text on your own computer by [Hex](https://github.com/anomalyco/hex). Put `hex` on your PATH and run `hex model install` once. The recording is a temporary file that is deleted as soon as it has been read.

`--stt <program>` uses any program that takes a WAV file (48 kHz, mono, 16-bit) and prints what was said.

## Test

```sh
marrow test pack/mods/synapse --sdk <marrow>
marrow fuse pack/mods -o synapse.clot --compile --sdk <marrow>
marrow pack pack -o dist --sdk <marrow>
cd companion && blood test && blood check && blood lint
```

How it works: [ARCHITECTURE.md](ARCHITECTURE.md). MIT license.
