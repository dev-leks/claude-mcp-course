# Claude MCP Course

Hands-on examples for learning the **Model Context Protocol (MCP)** with the Anthropic Python SDK. Each sub-project is self-contained and demonstrates a specific MCP feature.

## Prerequisites

- Python 3.10+
- [uv](https://github.com/astral-sh/uv) — `pip install uv`
- Anthropic API key

## Examples

### 1. `roots/` — File System Access with Roots

Demonstrates MCP *roots*: a security mechanism where the client declares which filesystem directories the server is allowed to access. Includes an interactive CLI chat with file listing and video conversion tools (requires FFmpeg).

```bash
cd roots
cp .env.example .env  # add your ANTHROPIC_API_KEY
uv sync
uv run main.py /path/to/directory
```

See [`roots/README.md`](roots/README.md) for full details.

### 2. `sampling/` — MCP Sampling and Progress

Demonstrates MCP *sampling*: the server delegates LLM calls back to the client, so the server never needs an API key. Also shows progress notifications and logging callbacks.

```bash
cd sampling
cp .env.example .env  # add your ANTHROPIC_API_KEY
uv sync
uv run client.py
```

### 3. `transport-http/` — Streamable HTTP Transport

Demonstrates running an MCP server over HTTP with SSE for streaming progress. Includes a browser-based demo page at `http://localhost:8000` that walks through the protocol step-by-step.

```bash
cd transport-http
uv sync
uv run main.py
```
