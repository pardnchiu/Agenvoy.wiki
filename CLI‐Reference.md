# CLI Reference

> [中文](https://github.com/agenvoy/Agenvoy/wiki/命令列參考)

## Top-level commands

```bash
agen new <name>           # Create a named cli- session and switch primary pointer
agen switch <name>        # Switch primary pointer to the cli- session whose bot.md name matches
agen config               # Open current CLI session's bot.md in $EDITOR
agen add                  # Interactive add provider/model
agen remove               # Interactive remove provider/model
agen planner              # Set planner model
agen reasoning            # Set planner reasoning level (low / medium / high / xhigh)
agen list                 # List registered models
agen list skill           # List available skills
agen mcp [list|add|remove]  # Manage MCP servers
agen cli <input...>       # Single-shot agent (each tool requires confirmation)
agen run <input...>       # Single-shot agent (auto-approve all tools)
```

## `make` shortcuts

```bash
make build                # Compile and install to /usr/local/bin/agen
make app                  # Full stack (TUI + Discord + REST API)
make discord              # Legacy Discord-only server
make cli <input...>       # Equivalent to: agen cli <input...>
make run <input...>       # Equivalent to: agen run <input...>
make new [name]           # Equivalent to: agen new [name]
make switch <name>        # Equivalent to: agen switch <name>
make mcp [list|add|remove]  # Equivalent to: agen mcp ...
make add / remove         # Provider / model add / remove
make config               # Open current session's bot.md in $EDITOR
make planner / reasoning  # Configure planner model / reasoning level
make models / skills      # List models / skills
make test                 # go test ./test/... -v -timeout 60s
```

## TUI shortcuts

| Key | Action |
|---|---|
| `Tab` | Toggle Content / Logs view |
| `Tab` (in input) | Switch input mode (Command / Message) |
| `Ctrl+P` | Toggle co-work dashboard |
| `↑` / `↓` | Scroll the active view |
| `Enter` | Submit input |
| `Ctrl+C` | Cancel current execution |
| `Esc` | Close popup / cancel |

## Input prefixes

Resolution order in `exec.Run()`:

1. `:bot` — session override
2. `MatchExternal` — external CLI agent dispatch
3. `MatchSkillCall` — skill activation

### `:name` session override (CLI / TUI only)

Run one command at a named session **without** changing the primary pointer:

```bash
make cli ":ship-v0.20 /commit-generate"
```

Composable with skills and external agents — order resolves left to right (`:bot` → external → skill → execute).

### External CLI prefixes

| Prefix | Mode | Tool |
|---|---|---|
| `/claude` | Read-only | `claude -p --disallowedTools=Edit,Write,NotebookEdit` |
| `/claude-allow` | Write | `claude -p --permission-mode acceptEdits` |
| `/codex` | Read-only | codex CLI (default sandbox) |
| `/codex-allow` | Write | codex CLI `--dangerously-bypass-approvals-and-sandbox` |
| `/gh` or `/copilot` | Read-only | `gh copilot -s` (no write variant) |
| `/gemini` | Read-only | `gemini --approval-mode plan --skip-trust` |
| `/gemini-allow` | Write | `gemini --yolo --skip-trust` |

### Skill prefixes

Any skill registered under `extensions/skills/<name>/` is triggered by `/<name>`:

```bash
make cli "/commit-generate"
make cli "/readme-generate private MIT"
```

## REST API

Started by `make app` (default port `:3000`).

| Endpoint | Description |
|---|---|
| `POST /v1/send` | Send a message; body `{sid?, persist?, text}` |
| `POST /v1/key` | Write a value to keychain |
| `GET /v1/key` | Read a value from keychain |
| `GET /v1/tools` | List registered tools |
| `POST /v1/tool/:tool_name` | Invoke a tool directly |
| `GET /v1/session/:sid/status` | Read `status.json` |
| `GET /v1/session/:sid/log` | SSE stream of `action.log` |

`POST /v1/send` semantics:

| `persist` | `sid` | Result |
|---|---|---|
| `false` (default) | empty | Creates `temp-<uuid>`, reaped after 1 h idle |
| `true` | empty | Creates `http-<uuid>`, retained permanently |
| any | provided | Uses the supplied sid (`persist` is ignored) |

## Environment variables

See [Configuration](https://github.com/agenvoy/Agenvoy/wiki/Configuration) for the full list.
