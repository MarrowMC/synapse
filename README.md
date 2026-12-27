# Synapse

Talk to your coding agent from inside Minecraft. Type `/ai make the fog warmer`, or hold `R` and say it. The agent edits your [Marrow](https://github.com/MarrowMC/marrow) mod, the mod reloads, and the answer appears in chat. You never leave the world.

It is two small parts:

- **The mod** (119 KiB) passes on what you type or say. With the key up, a tick is one key check and no allocation.
- **`synapsed`** (780 KiB) runs beside the game, starts your agent and sends its answer back. Nothing slow happens inside the game.

## Set up

You need Minecraft `26.4.1` with Marrow `0.3.8` or newer, and Blood `0.0.22`.

```sh
marrow fuse . -o synapse.clot --compile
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

| | |
| --- | --- |
| `/ai <prompt>` | Ask the agent. `/syn` and `/synapse` work too |
| Hold `R` | Say it instead, up to a minute |
| `/ai status` | What is it doing? |
| `/ai cancel` | Stop it |

These commands stay on your computer and are never sent to a server. One prompt runs at a time, and the next one continues the same conversation.

## Any agent

| | |
| --- | --- |
| `--agent claude` | Claude Code |
| `--agent codex` | Codex |
| `--agent cursor` | Cursor's `cursor-agent`, after `agent login` |
| `--agent opencode` | OpenCode |
| `-- <program> [args...]` | Any program that reads a prompt on stdin and prints an answer |

`synapsed` starts the agent in `--mod-dir` with your own login and settings. Claude and Codex may edit files there.

### Or the agent you already have open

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

The second server is Marrow's own and optional: with it the agent can also see and drive the game. Then:

| | |
| --- | --- |
| Claude Code 2.1.345+ | Start it with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1` set, say "subscribe to player.prompt" and approve it |
| OpenCode 2 | Say "make an automation in this session that runs on the player.prompt event of synapse, does what the text asks and answers with its reply tool" |
| Others, such as Codex | Say "listen to the game" |

The first two use [MCP Events](https://modelcontextprotocol.io/extensions/events/overview): the agent sleeps until you say something, and waiting costs nothing. It is a beta standard, and Claude Code pauses after 20 answers until you type something in its own window. Agents without events keep asking instead, which costs a small model turn every quiet minute.

Let one agent listen at a time. `/ai cancel` drops the request, but only the agent itself can stop its work.

## Voice

Speech is turned into text on your own computer by [Hex](https://github.com/anomalyco/hex). Put `hex` on your PATH and run `hex model install` once. The recording is a temporary file that is deleted as soon as it has been read.

`--stt <program>` uses something else: any program that takes a WAV file (48 kHz, mono, 16-bit) and prints what was said.

## Test

```sh
marrow test . && marrow check . --strict-wiring
cd companion && blood test && blood check && blood lint
```

How it works: [ARCHITECTURE.md](ARCHITECTURE.md). MIT license.
