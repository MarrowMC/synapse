# How Synapse works

```text
 Minecraft + Synapse mod                          synapsed
 /ai <prompt>, hold R  -- Core.dev_emit -------->  GET /dev-events, every 200 ms
                                                   |-- hex transcribe <wav>
                                                   |-- your agent, prompt on stdin
                                                   |-- marrow dev --json (--dev)
 chat, line above the hotbar  <-- POST /act -----  local_msg
```

Both arrows are Marrow's own control server on `127.0.0.1`. `synapsed` finds its port and token in `<game>/.marrow/control.json`. The mod opens no socket, reads no file and never polls.

## Mod to companion

`Core.dev_emit(tag, payload)`. When nothing listens it returns `false` and the player is told.

| Tag | Payload |
| --- | --- |
| 1 prompt | UTF-8 text |
| 2 cancel | |
| 3 status | |
| 4 voice | 48 kHz mono little-endian `i16`. An empty one starts a recording |
| 5 voice end | |

Marrow keeps the last 1 MiB of events, about 11 seconds of voice, so `synapsed` has to fall that far behind before sound is lost. When it connects it skips everything older: a prompt never runs twice.

## Companion

| File | |
| --- | --- |
| `job.blood` | What is running, and what each event does next. Pure |
| `agent.blood` | The command line of each agent, and trimming output to one chat line |
| `child.blood` | A program that runs without blocking the loop |
| `game.blood` | Marrow's control server and the WAV header |
| `mcp.blood` | The MCP messages of `--mcp` |
| `main.blood` | Options and the loop |

Choices worth knowing:

- **Prompts go in on stdin, never as an argument.** npm installs agents on Windows as `.cmd` files, and `cmd.exe` would run parts of a prompt.
- **Stopping an agent stops everything it started**, on cancel and when `synapsed` exits.
- **An answer does not wait for helpers.** An agent may leave a process behind that holds its output open. The answer is shown when the agent itself ends.
- **No time limit.** Agents may work for minutes. The player sees the seconds count and can cancel.
- **Agent output is untrusted.** Escape codes and Minecraft formatting are removed before it reaches chat.
- **The MCP server only adds the player.** `marrow mcp` already looks at the game and drives it. Prompts are pushed over MCP Events (`events/stream`, event `player.prompt`), which Claude Code and OpenCode both know. `wait_for_player` is for agents without it. Claude Code's own channels are not used: they need a development flag and do not work beside events. `--mcp` leaves the game alone until the agent first uses a tool, because agents start every server they know, and keeps a prompt when the agent gives up on a call.
- **Speech to text is a command, not a protocol.** Hex also has a local HTTP service that keeps its model loaded, which would be faster, but a command fits every transcriber.

## Marrow's Mod Workbench

`marrow dev --workbench` also runs an agent from the game. It makes sandboxed mods inside the game folder from a screen. Synapse works on the mod project you already have, by chat or voice, with the agent and conversation you already use.
