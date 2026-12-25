# Synapse

Tiny, zero-bloat in-game bridge for working with **any** coding agent in real time while playing a [Marrow](https://github.com/MarrowMC/marrow) mod on Minecraft `26.4.1`, with **local-first on-device voice transcription**.

## Design

- **Zero frame-time impact:** All network I/O, agent CLI/queue calls, and speech-to-text run out-of-process in `synapsed`. The in-game mod is client-only (`side: .Client`), requests only `[.Input, .Hud, .Files]`, builds to **`136 KiB` release `.dll`**, and allocates zero heap bytes on idle or unchanged ticks.
- **Agent-agnostic:** Works with Claude Code (`--agent claude`), Codex (`--agent codex`), OpenCode (`--agent opencode`), Cursor / MCP agents (`--agent queue`), or any custom CLI (`--agent cmd:<prog> [args...]`). Prompts are passed directly as argv items, never through a shell.
- **Local-first voice STT:** Reuses [Hex](https://github.com/anomalyco/hex) (MIT) API v2 (`POST /transcriptions` over authenticated loopback `127.0.0.1`) so audio stays on-device with zero cloud dependency. OpenCode's `POST /api/experimental/generate/transcription` is an optional secondary backend (`--stt opencode`).
- **Reuses existing Marrow plumbing:** `.ClientCommand`, `marrow.Ui.add_client_message`, `marrow.Core.log`, `marrow.Files`, `marrow dev --json`, and `marrow mcp`.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the verified Hex API v2 contract, `SYN1` protocol, and upstream Marrow issues.

## In-Game Commands (strictly local)

| Command | Effect |
| --- | --- |
| `/synapse <prompt>` (or `/syn`, `/ai`) | Emit a `SYN1` prompt locally without sending it to the game server |
| `/synapse status` | Print current bridge state locally |
| `/synapse cancel` | Cancel the active request |

## Companion (`synapsed`)

Zero external dependencies (`deps: []`), pure Blood (`656 KiB` release binary):

```sh
# Claude Code, Codex, OpenCode, Cursor/MCP queue, or custom CLI
synapsed --game-dir <dir> --mod-dir <mod-dir> --agent claude
synapsed --game-dir <dir> --mod-dir <mod-dir> --agent codex
synapsed --game-dir <dir> --mod-dir <mod-dir> --agent opencode
synapsed --game-dir <dir> --mod-dir <mod-dir> --agent queue

# Local on-device transcription via Hex API v2 (accepts .wav or raw 48 kHz mono .pcm48)
synapsed transcribe clip.pcm48 --stt hex --hex-ready '<ready-json>' --stt-model parakeet-tdt_ctc-110m
```

## Test & Build

Requires `blood 0.0.22+` and Marrow `0.3.7` SDK.

```sh
# Mod
marrow test . --sdk <path-to-marrow-sdk>
marrow check . --strict-wiring
marrow build . --release

# Companion
cd companion
blood test && blood check && blood lint && blood build --release
```

## Upstream Marrow Issues Filed

- `MarrowMC/marrow#596`: Expose `mod` and `all` filters in `mc_logs` inside `marrow mcp`.
- `MarrowMC/marrow#597`: Add `local_msg` action to `POST /act`.
- `MarrowMC/marrow#598`: Optional non-log mod-to-host dev event channel and streaming `/logs`.

MIT license.
