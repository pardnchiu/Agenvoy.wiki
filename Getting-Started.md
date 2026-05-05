# Getting Started

> [中文](https://github.com/agenvoy/Agenvoy/wiki/新手入門)

## Prerequisites

- Go 1.25.1 or higher
- Linux (full sandbox via bubblewrap) or macOS (sandbox-exec)
- At least one LLM provider account (Copilot subscription, or an API key for OpenAI / Claude / Gemini / Nvidia)
- Optional: `pdftotext` (poppler-utils) if `read_file` needs to parse PDFs
- Optional: `OPENAI_API_KEY` to enable semantic search (`text-embedding-3-small`)

## Install

```bash
git clone https://github.com/pardnchiu/agenvoy.git
cd agenvoy
make build
```

`make build` compiles, embeds the latest git tag as `projectVersion`, and installs the binary to `/usr/local/bin/agen`.

## Configure at least one provider

Agenvoy needs at least one LLM provider to operate. Run:

```bash
agen add
```

The interactive prompt walks through provider selection, model choice, and credential storage. Tokens land in the OS keychain (`security` on macOS, `secret-tool` on Linux, file fallback otherwise) under the service name `agenvoy`.

The main config lives at `~/.config/agenvoy/config.json`.

## First run

```bash
# Create a named cli- session and switch the primary pointer
agen new my-assistant

# Launch the full stack
make app
```

Once the TUI is up, type into the input panel and press **Enter**. Use `Tab` to switch between the Content and Logs views.

For one-shot CLI usage:

```bash
make cli "summarize the latest changes in main.go"
make run "use playwright to open example.com and screenshot"
```

`make cli` requires you to confirm each non-read-only tool call; `make run` auto-approves everything.

## Next steps

- [Core Concepts](https://github.com/agenvoy/Agenvoy/wiki/Core-Concepts) — how sessions, agents, and the iteration loop fit together
- [Providers](https://github.com/agenvoy/Agenvoy/wiki/Providers) — supported LLM backends
- [MCP Integration](https://github.com/agenvoy/Agenvoy/wiki/MCP-Integration) — plug in external tool servers
- [CLI Reference](https://github.com/agenvoy/Agenvoy/wiki/CLI-Reference) — full command list
