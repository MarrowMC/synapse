# Synapse Architecture

Synapse connects a live Marrow (`26.4.1`) game session to a coding agent with **zero frame-time impact** and **zero rebuilt infrastructure**.

## Findings (Verified Against Marrow `v0.3.7` and `anomalyco/opencode`)

### 1. OpenCode Voice Transcription (STT)
Inspected `anomalyco/opencode`:
- **Stateless STT route exists:** `POST /api/experimental/generate/transcription` (`packages/protocol/src/groups/generate.ts`, `packages/server/src/handlers/generate.ts`, backed by `packages/ai/src/transcription.ts` and `packages/ai-rs/crates/opencode-ai/src/protocols/openai_transcription.rs`).
  - Accepts `{ model: Model.Ref, audio: { data: base64, mime }, language?, prompt?, timestamps? }`.
  - Returns `{ data: { text, language?, duration?, segments?, words?, cost?, tokens? } }`.
  - Works with dedicated transcription models (e.g. Whisper, Deepgram, AssemblyAI, ElevenLabs, Google) and audio-capable chat models.
- **Experimental live voice routes also exist:** `GET /api/experimental/voice/models` and `POST /api/experimental/voice/session` (`packages/protocol/src/groups/voice.ts`) for WebRTC/WebSocket Realtime voice sessions.
- **No bundled offline Whisper model:** OpenCode proxies transcription through configured providers.
- **Decision:** Do **not** embed `@opencode/ai` (TypeScript/Effect) or write a second STT client. The companion (`synapsed`) calls `POST /api/experimental/generate/transcription` on the local OpenCode server, keeping credentials strictly inside OpenCode.

### 2. Marrow `v0.3.7` Plumbing Reused
- **Prompt input:** `.ClientCommand` (`HOOK_CLIENT_COMMAND = 1 << 45`, requires `.Input`). Intercepts `/synapse`, `/syn`, and `/ai` locally via `marrow.Core.command_text()` + `marrow.Core.cancel_event()`.
- **Local display:** `marrow.Ui.add_client_message(text, kind)` (`CLIENT_MSG_SYSTEM = 0` for replies, `CLIENT_MSG_ACTIONBAR = 2` for live status, max `1024` bytes). Never sends anything to the game server.
- **Mod -> companion:** `marrow.Core.log(info, "SYN1\t...")` into the host log ring, read via `<gameDir>/.marrow/control.json` (`GET /logs?mod=synapse&since=<seq>`).
- **Companion -> mod:** atomic writes to `<gameDir>/config/synapse/status.tsv`, read via client-only `marrow.Files` (`SVC_FILES = 15`, zero network cap).
- **Hot reload & tools:** `marrow dev --json` (native OS watcher, `39.7 ms` p50, `0` idle scans/s) and `marrow mcp` (`mc_state`, `mc_tree`, `mc_act`, `mc_wait`, `mc_bench`, `mc_logs`, `mc_screenshot`).
- **Voice capture (slice 2):** `marrow.Mic` (48 kHz mono `i16`, `-Dmarrow.mic.wav` headless fixture) + Earshot/Murmur VAD and denoise patterns, downsampled to 16 kHz mono WAV for OpenCode transcription.

### 3. Upstream Marrow Issues Filed
- `MarrowMC/marrow#596`: Expose `mod` and `all` filters in `mc_logs` inside `marrow mcp`.
- `MarrowMC/marrow#597`: Add `local_msg` action to `POST /act` so companions can display local chat/actionbar status without mod-side file polling.
- `MarrowMC/marrow#598`: Optional non-log mod-to-host dev event channel and streaming `GET /logs` (removes `Core.log` 20 lines/s and 1024 B limits for voice/dev tools).

## Two-Process Design

```text
+-----------------------------------+        +------------------------------------------+
| Minecraft 26.4.1 + Synapse mod    |        | synapsed (out-of-process companion)      |
| (side: .Client, zero .Net)        |        |                                          |
|                                   |  log   | - polls GET /logs?mod=synapse (control)  |
| /synapse <prompt>                 |------->| - sends prompt to OpenCode local API     |
|   -> .ClientCommand + cancel      |        | - supervises `marrow dev --json`         |
|   -> Core.log("SYN1\t...")        |        | - (slice 2) WAV -> OpenCode STT route    |
|                                   | status |                                          |
| on_client_tick (throttled, 0-alloc|<-------| - writes config/synapse/status.tsv       |
|   -> Files.read("status.tsv")     |  tsv   |   atomically (temp + rename)             |
|   -> Ui.add_client_message(...)   |        +------------------------------------------+
+-----------------------------------+
```

## Protocol (`SYN1`, single-line TSV)

### Mod -> Companion (`Core.log`, level `Info`)
- `SYN1\tPROMPT\t<seq>\t<text>` (text: `1..=256` UTF-8 bytes, no control chars or tabs)
- `SYN1\tCANCEL\t<seq>`

### Companion -> Mod (`config/synapse/status.tsv`, max `1024` bytes)
- `SYN1\t<seq>\tWORKING\t<text>` -> actionbar status
- `SYN1\t<seq>\tRELOADING\t<text>` -> actionbar status
- `SYN1\t<seq>\tREPLY\t<text>` -> chat reply, returns state to `Idle`
- `SYN1\t<seq>\tERROR\t<text>` -> chat error, returns state to `Idle`
- `SYN1\t<seq>\tCANCELLED\t<text>` -> actionbar notice, returns state to `Idle`

Once `MarrowMC/marrow#597` lands, the `config/synapse/status.tsv` path can be replaced directly with `POST /act {"type":"local_msg"}` and the tick poll shrinks to zero.

## State Machine (`state.blood`)

Illegal states are unrepresentable via a single `BridgeState` enum:
- `Idle`
- `Pending { seq }` (prompt emitted, awaiting companion ack)
- `Working { seq }` (agent running)
- `Reloading { seq }` (hot-reload in progress)

All transitions go through `step(state, event) -> StepEffects`. Duplicate or stale remote events (`seq <= last_seen_seq` for terminal updates) are ignored without emitting duplicate messages.

## Vertical Slices
1. **Slice 1 (current):** Tiny client-only Synapse Blood mod (`protocol.blood`, `state.blood`, `hooks.blood`, `tests.blood`) with `.ClientCommand`, `SYN1` codec, explicit state machine, throttled zero-alloc `Files.read` polling, local chat/actionbar output, and `SimHost` tests.
2. **Slice 2:** Minimal pure-Blood companion (`synapsed`) bridging `.marrow/control.json` (`GET /logs?mod=synapse`), OpenCode local API, `marrow dev --json`, and atomic `status.tsv` writes.
3. **Slice 3:** Push-to-talk voice prompting using Earshot/Murmur VAD + denoise + 16 kHz WAV encoding sent to `POST /api/experimental/generate/transcription`.
