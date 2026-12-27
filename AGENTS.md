# Synapse Repository Rules

Synapse is a minimal, real-time in-game bridge between a running Minecraft (`26.4.1`, Marrow) instance and your coding agent.

## Core Principles
- **Tiny and zero-bloat:** Keep every file small, focused, and under 800 non-test lines. Prefer the smallest clean implementation over abstractions or speculative config knobs.
- **Zero frame-time impact:** All network I/O, LLM/agent calls, file watching, and speech-to-text work run strictly **out-of-process** in the companion (`synapsed`). Inside the mod, keep tick hooks throttled, non-blocking, and allocation-free on unchanged state.
- **Reuse existing Marrow and agent plumbing:** Never rebuild a hot-reloader, file watcher, CLI, MCP server, or STT engine. The mod talks through `marrow.Core.dev_emit` and nothing else; answers come back through `POST /act` `local_msg`. Reuse `marrow dev`, `marrow mcp`, `.marrow/control.json`, `marrow.Mic` and `.ClientCommand`. Speech to text is a command that takes a WAV file (`hex transcribe` by default, on-device). Agents are command lines that read the prompt on stdin, never in an argument, or connect themselves through `synapsed --mcp`, which only offers what `marrow mcp` lacks: hearing the player (the MCP Events event `player.prompt`, or the `wait_for_player` tool) and answering them.
- **No silent fallbacks or stubs:** Illegal states are unrepresentable. Use explicit `enum State` + pure `step(state, event) -> Effects` state machines instead of boolean flag combos. Validate once at boundaries and fail loudly with concise, actionable messages.
- **One canonical path:** No compatibility shims, Forge/Fabric/Mixin layers, or deprecated aliases.

## Blood & Marrow Hygiene
- Target `blood 0.0.22+` and Marrow SDK `^0.3.8` on unmodified vanilla Minecraft `26.4.1`.
- Portability rules: no `let mut`, no `/* */` block comments, no `as` casts, explicit `pub`/`priv` on top-level items and struct fields, `.len()`, `unloaded: ["marrow.blood"]` in `package.blood`, and `///` doc comments directly above every `pub` item (no blank line between doc and item).
- Never unload a Blood `--cdylib`.
- Pass a unique `--db` path under a temp directory for concurrent `blood` runs.
- Keep zero hardcoded personal paths, secrets, tokens, or `.marrow/control.json` contents in git.

## Testing & Verification
- Selective, high-signal tests only: exercise boundaries, state transitions, wire codecs, `SimHost` end-to-end flows, and `@budget(max_heap_allocs: 0)` on hot paths.
- Every bug-fix test must be seen failing before the fix.
- Finish gate: `marrow test . --sdk <sdk>` and `blood check` + `blood lint` clean.
- Run a quick rmslop pass before every PR: strip dead code, speculative try/catch, redundant comments, and unused symbols.

## Writing Style
- Plain, short, human prose.
- No em dashes (U+2014) in code, comments, docs, commits, issues, or PRs.
- No AI model IDs or codenames anywhere in the repository.
