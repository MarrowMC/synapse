# Synapse

Tiny, zero-bloat in-game bridge for working with your coding agent in real time while playing a [Marrow](https://github.com/MarrowMC/marrow) mod on Minecraft `26.4.1`.

Status: early vertical slice (`0.1.0`). The client-only Blood mod compiles and passes `SimHost` tests; the out-of-process companion (`synapsed`) and push-to-talk voice integration via OpenCode's transcription route are next.

## Design

- **Zero frame-time impact:** All network I/O, agent calls, file watching, and speech-to-text run out-of-process. The mod itself is client-only (`side: .Client`), requests only `[.Input, .Hud, .Files]`, uses fixed 1 KiB buffers, and allocates zero heap bytes on idle or unchanged ticks.
- **Reuses existing plumbing:** `.ClientCommand`, `marrow.Ui.add_client_message`, `marrow.Core.log`, `marrow.Files`, `marrow dev --json`, `marrow mcp`, and OpenCode's local server API (including `POST /api/experimental/generate/transcription` for voice STT).
- **Explicit state machine:** `BridgeState` (`Idle`, `Pending`, `Working`, `Reloading`) with pure `step(state, event) -> StepEffects`.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the verified protocol, OpenCode STT findings, and companion roadmap.

## Commands (in-game, strictly local)

| Command | Effect |
| --- | --- |
| `/synapse <prompt>` (or `/syn`, `/ai`) | Emit a `SYN1` prompt locally without sending it to the game server |
| `/synapse status` | Print current bridge state locally |
| `/synapse cancel` | Cancel the active request |

## Test & Check

Requires `blood 0.0.22+` and Marrow `0.3.7` SDK.

```sh
marrow test . --sdk <path-to-marrow-sdk>
marrow check .
```

## Upstream Issues Filed

- `MarrowMC/marrow#596`: Expose `mod` and `all` filters in `mc_logs` inside `marrow mcp`.
- `MarrowMC/marrow#597`: Add `local_msg` action to `POST /act`.
- `MarrowMC/marrow#598`: Optional non-log mod-to-host dev event channel and streaming `/logs`.

MIT license.
