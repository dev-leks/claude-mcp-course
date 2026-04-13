# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Educational course repository demonstrating three distinct MCP (Model Context Protocol) features. Each subdirectory is a fully self-contained Python project managed with `uv`.

## Commands

All sub-projects follow the same pattern:

```bash
# Install dependencies (run once per sub-project)
uv sync

# roots/ - Interactive CLI chat with filesystem access
cd roots && uv run main.py <root1> [root2] ...

# sampling/ - MCP sampling and progress demo
cd sampling && uv run client.py

# transport-http/ - Streamable HTTP transport server (starts at http://localhost:8000)
cd transport-http && uv run main.py
```

No test suite, linting, or build scripts exist in this repo.

## Architecture

### Sub-projects

**`roots/`** — Full interactive CLI chat app demonstrating MCP *roots* (a security mechanism where the client declares which filesystem paths the server may access).
- The client owns the allowed-roots list and responds to server callbacks via `list_roots_callback`
- `mcp_server.py` runs as a subprocess over stdio; it calls `ctx.session.list_roots()` to fetch roots and enforces path-within-roots checks on every tool call
- `core/chat.py` → `core/cli_chat.py` → `core/cli.py` forms the UI/chat stack; `core/tools.py` routes tool calls across multiple named `MCPClient` instances

**`sampling/`** — Demonstrates MCP *sampling*: the server delegates LLM calls back to the client (server never holds an API key). The client provides a `sampling_callback` that receives `CreateMessageRequestParams` and calls `AsyncAnthropic` directly.

**`transport-http/`** — MCP server over HTTP (streamable-http transport) with SSE for progress. `stateless_http=True` enables horizontal scaling. `index.html` is a self-contained browser demo walking through the protocol steps manually (initialize → session ID → tools/call → SSE stream).

### Key patterns

- **FastMCP decorator pattern**: servers use `@mcp.tool()` on async functions; `Context` is injected via a trailing `ctx: Context` parameter
- **stdio transport**: `roots` and `sampling` servers run as child processes (`uv run server.py`), communicating over stdin/stdout
- **No shared code across sub-projects**: each is entirely standalone; `MCPClient` in `roots` is not reused elsewhere

## Configuration

- `ANTHROPIC_API_KEY` — required in each sub-project's `.env`
- `CLAUDE_MODEL` — optional model override (roots only), defaults to `claude-sonnet-4-0`
