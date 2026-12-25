# Synapse Architecture

Synapse connects a live Marrow (`26.4.1`) game session to **any** coding agent (Claude Code, Codex, OpenCode, Cursor, or custom) with **zero frame-time impact**, **local-first on-device voice transcription**, and **zero rebuilt infrastructure**.

## Verified Findings

### 1. Local On-Device Voice Transcription (`anomalyco/hex`, MIT)
Inspected `anomalyco/hex` (`docs/specs/local-transcription-service.md`):
- **Standalone embedded local STT service exists:** `hex service --embedded` binds `127.0.0.1:0` and prints one JSON ready line to stdout:
  `{"type":"ready","url":"http://127.0.0.1:<port>","token":"hex_...","apiVersion":"2","pid":<pid>}`
  with stdin EOF acting as the lifetime lease.
- **API v2 wire contract:**
  - `GET /health`, `GET /capabilities`, `GET /models`, `POST /models/{id}/prepare`
  - `POST /transcriptions?model=<id>&language=<lang>` with `Authorization: Bearer <token>`, `Content-Type: audio/wav`, explicit `Content-Length` (no chunked encoding). Returns `{"transcript":"...","durationMs":...}`.
- **100% offline after one-time model download:** runs GGUF speech models (such as Parakeet TDT-CTC 110M Q8_0, ~135 MB, CC BY 4.0) via `transcribe.cpp` / `whisper.cpp` / `ggml` with Vulkan 1.2 / Metal / CPU acceleration.
- **Never opens the microphone:** the host owns capture (`marrow.Mic` + Earshot/Murmur VAD/denoise ideas) and sends completed PCM WAV over localhost.
- **Decision:** Local on-device Hex API v2 is the **primary** STT backend. Audio stays on the user's machine.

### 2. Optional OpenCode Voice Transcription (`anomalyco/opencode`)
- OpenCode exposes `POST /api/experimental/generate/transcription` (stateless base64 audio -> `{ data: { text } }`) backed by configured providers, plus experimental Realtime voice routes (`/api/experimental/voice/*`).
- OpenCode has no bundled offline Whisper model.
- **Decision:** Keep OpenCode's endpoint strictly as an **optional** secondary STT backend (`--stt opencode`), never a hard dependency.

### 3. Agent-Agnostic Design
`synapsed` supports every coding agent through one small adapter enum (`companion/agent.blood`):
- `claude`: `claude -p <prompt> --output-format text`
- `codex`: `codex exec <prompt>`
- `opencode`: `opencode run <prompt>`
- `cmd:<program> [args...]`: any custom CLI (prompt passed directly as argv, never via shell)
- `queue` / `queue:<dir>`: universal inbox/outbox (`inbox.ndjson` + `status.tsv`) for Cursor, MCP agents, or scripts using `marrow mcp` directly.

### 4. Marrow `v0.3.7` Plumbing Reused
- `.ClientCommand` (`HOOK_CLIENT_COMMAND`, requires `.Input`) intercepts `/synapse`, `/syn`, and `/ai` locally via `marrow.Core.command_text()` + `marrow.Core.cancel_event()`.
- `marrow.Ui.add_client_message` shows replies (`CLIENT_MSG_SYSTEM`) and status (`CLIENT_MSG_ACTIONBAR`) strictly locally.
- `marrow.Core.log` emits `SYN1` lines into the host log ring, consumed via `.marrow/control.json` (`GET /logs?mod=synapse&since=<seq>`).
- `marrow.Files` (`SVC_FILES`, client-only, read-only) reads `<gameDir>/config/synapse/status.tsv` into a fixed 1 KiB buffer, keeping `.Net` and `.Mic` off the base mod.
- `marrow dev --json` and `marrow mcp` handle file watching, hot reload, and game inspection.

### 5. Upstream Marrow Issues Filed
- `MarrowMC/marrow#596`: Expose `mod` and `all` filters in `mc_logs` inside `marrow mcp`.
- `MarrowMC/marrow#597`: Add `local_msg` action to `POST /act` (replaces tick-side `status.tsv` polling once landed).
- `MarrowMC/marrow#598`: Optional non-log mod-to-host dev event channel and streaming `GET /logs`.

## Two-Process Architecture

```text
+-----------------------------------+        +-------------------------------------------+
| Minecraft 26.4.1 + Synapse mod    |        | synapsed (pure-Blood companion, deps: []) |
| (side: .Client, 136 KiB release)  |        |                                           |
|                                   |  log   | - polls GET /logs?mod=synapse (control)   |
| /synapse <prompt>                 |------->| - dispatches to ANY agent:                |
|   -> .ClientCommand + cancel      |        |     claude | codex | opencode | cmd | q   |
|   -> Core.log("SYN1\t...")        |        | - local-first STT:                        |
|                                   | status |     Hex API v2 (127.0.0.1, offline GGUF)  |
| on_client_tick (throttled, 0-alloc|<-------|     or optional OpenCode STT route        |
|   -> Files.read("status.tsv")     |  tsv   | - writes config/synapse/status.tsv atomic |
+-----------------------------------+        +-------------------------------------------+
```

## Protocol (`SYN1`, single-line TSV)

### Mod -> Companion (`Core.log`, level `Info`)
- `SYN1\tPROMPT\t<seq>\t<text>` (`1..=256` UTF-8 bytes, no control chars or tabs)
- `SYN1\tCANCEL\t<seq>`

### Companion -> Mod (`config/synapse/status.tsv`, max `1024` bytes)
- `SYN1\t<seq>\tWORKING\t<text>` -> actionbar
- `SYN1\t<seq>\tRELOADING\t<text>` -> actionbar
- `SYN1\t<seq>\tREPLY\t<text>` -> chat reply, returns state to `Idle`
- `SYN1\t<seq>\tERROR\t<text>` -> chat error, returns state to `Idle`
- `SYN1\t<seq>\tCANCELLED\t<text>` -> actionbar, returns state to `Idle`

## Layout
- Root package (`synapse`): ultra-tiny client-only Blood mod (`protocol.blood`, `state.blood`, `hooks.blood`, `tests.blood`).
- `companion/` (`synapsed`): zero-dependency pure-Blood companion (`voice.blood`, `stt.blood`, `agent.blood`, `bridge.blood`, `main.blood`, `tests.blood`).
