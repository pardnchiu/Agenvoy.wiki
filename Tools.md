# Tools

> [中文](https://github.com/agenvoy/Agenvoy/wiki/工具系統)

## Built-in tools

### File operations

| Tool | Description |
|---|---|
| `read_file` | Read a file (text, PDF via `pdftotext`, CSV/TSV → JSON 2D array, image dispatch error to `read_image`) |
| `write_file` | Create or fully overwrite a file |
| `patch_file` | Precise string replacement (supports `replace_all`) |
| `list_files` | List a directory's contents |
| `glob_files` | Glob pattern search |
| `search_content` | Regex search inside file contents |

### Web (read-only, mostly concurrent)

| Tool | Concurrent | Description |
|---|---|---|
| `fetch_page` | ✓ | Fetch a web page (readability + 4xx/5xx skip cache via ToriiDB) |
| `save_page_to_file` | | Fetch and persist to local file |
| `search_web` | | DuckDuckGo lite endpoint, package-level rate limit (2 s gap) |
| `fetch_google_rss` | ✓ | Google News RSS |
| `fetch_yahoo_finance` | ✓ | Stock and financial data |
| `fetch_youtube_transcript` | ✓ | YouTube subtitle fetch |
| `send_http_request` | ✓ | Raw HTTP request, returns status + headers + body |
| `calculator` | ✓ | Math expression evaluator |

### Agent orchestration

| Tool | Description |
|---|---|
| `invoke_subagent` | In-process subagent (no HTTP); supports `name` / `session_id` / `model` / `system_prompt` / `exclude_tools` |
| `invoke_external_agent` | One-shot external CLI (claude / codex / copilot / gemini); `readonly` flag controls write permission |
| `cross_review_with_external_agents` | Chain four external CLIs through up to three review rounds (`MaxVerifyRounds=3`) |
| `review_result` | Internal priority-model self-review |
| `ask_user` | Free-text / single-select / multi-select prompts (gating depends on session prefix) |

### Memory

| Tool | Description |
|---|---|
| `search_conversation_history` | Keyword + semantic dual-track over the current session's history |
| `remember_error` | Record a tool error with resolution / strategy |
| `search_error_memory` | Cross-session semantic search over error memory |
| `read_error_memory` | Read a specific error entry by key |

### Skill discovery

| Tool | Description |
|---|---|
| `activate_skill` | Load a skill into the current loop (synthesizes a tool_call/tool_result pair into ToolHistories) |
| `search_tools` | Search the registered tool catalog |
| `list_tools` | List all registered tools |

### System

| Tool | Description |
|---|---|
| `run_command` | Execute a system command (argv-only schema, sandbox-wrapped via `go-pkg/sandbox`) |

### Scheduler

| Tool | Description |
|---|---|
| `add_task` / `get_task` / `list_tasks` / `update_task` / `remove_task` | One-shot scheduled tasks |
| `add_cron` / `get_cron` / `list_crons` / `update_cron` / `remove_cron` | Recurring cron tasks |
| `read_script` / `update_script` | Read or update scheduled scripts |

## Tool extension

### Script tools (`script_*`)

Drop a Python / Node.js / shell script under `extensions/scripts/<name>/` along with a `tool.json` descriptor. Agenvoy auto-registers it as `script_<name>` at startup.

```
extensions/scripts/my-tool/
├── tool.json     # name, description, parameter schema, command
└── run.py        # actual script
```

### API tools (`api_*`)

Drop a JSON file under `extensions/apis/<name>.json` describing a REST endpoint. It auto-registers as `api_<name>`.

> **Confirm gate** — `api_*` tools are **not** prefix-exempt from confirmation. Users may define destructive endpoints (DELETE / POST writes), so `agen cli` confirms each call. Use `agen run` for batch auto-approval.

### MCP tools (`mcp__*`)

Tools exposed by an MCP server are auto-registered as `mcp__<server>__<tool>`. See [MCP Integration](https://github.com/agenvoy/Agenvoy/wiki/MCP-Integration) for configuration. MCP tool output is capped at **1 MiB** per call to keep tool results within provider limits.

## Tool concurrency markers

Tools have two independent flags:

- `ReadOnly` — exempts from confirm gate when `agen cli` is in use
- `Concurrent` — opts into Pass 2 fan-out (parallel goroutine per call)

Adding `Concurrent: true` requires both "no side effects" and "upstream allows parallelism". The current concurrent set is documented in [Core Concepts](Core-Concepts.md#three-pass-tool-concurrency).
