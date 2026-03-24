# Architecture

Agent-CoreX is built as a three-layer system: a CLI/gateway layer, a retrieval engine, and a tool registry that aggregates external MCP servers.

---

## System Overview

```
┌──────────────────────────────────────────────────┐
│         AI Tools (Claude / Cursor / VS Code)      │
│              communicate via stdio                │
└────────────────────┬─────────────────────────────┘
                     │ JSON-RPC 2.0
┌────────────────────▼─────────────────────────────┐
│              MCP Gateway Server                   │
│           (agent-corex serve)                     │
├──────────────────────────────────────────────────┤
│   Auth Middleware      │     Tool Router           │
│   - API key check      │     - Route requests      │
│   - Enterprise gating  │     - Dispatch tools      │
├──────────────────────────────────────────────────┤
│              Retrieval Engine                     │
│   ┌──────────┐  ┌─────────────┐  ┌───────────┐  │
│   │ Keyword  │  │   Hybrid    │  │ Embedding │  │
│   │ Scorer   │  │   Scorer    │  │  Indexer  │  │
│   └──────────┘  └─────────────┘  └───────────┘  │
├──────────────────────────────────────────────────┤
│              Tool Registry                        │
│   ┌──────────────────────────────────────────┐   │
│   │  MCP Manager → MCP Clients (subprocess)  │   │
│   └──────────────────────────────────────────┘   │
├──────────────────────────────────────────────────┤
│         External MCP Servers (via stdio)          │
│  filesystem │ git │ memory │ browser │ custom...  │
└──────────────────────────────────────────────────┘
```

---

## Layer 1: Gateway & CLI

### MCP Gateway (`agent_core/gateway/`)

The gateway is a **JSON-RPC 2.0 server** that communicates over stdio. AI tools like Claude Desktop launch it as a subprocess and exchange messages.

**Supported methods:**

| Method | Purpose |
|--------|---------|
| `initialize` | Handshake — returns server capabilities |
| `tools/list` | Returns all available tools |
| `tools/call` | Executes a tool with given arguments |

**Key files:**
- `gateway_server.py` — JSON-RPC message handler
- `auth_middleware.py` — API key validation
- `tool_router.py` — Routes calls to the right tool + enterprise gating

### CLI (`agent_core/cli/main.py`)

A Typer-based CLI with 30+ commands. Entry point: `agent-corex`.

---

## Layer 2: Retrieval Engine (`agent_core/retrieval/`)

The retrieval engine ranks tools by relevance to a query. Three modes are supported:

### Keyword Scoring (`scorer.py`)
- Tokenizes query and tool names/descriptions
- Calculates word overlap percentage
- No ML model required — always available
- Best for: simple, fast lookups

### Hybrid Scoring (`hybrid_scorer.py`) — Recommended
- **30% keyword score + 70% embedding score**
- Falls back to keyword-only if embedding model unavailable
- Best balance of speed and accuracy

### Embedding Scoring (`embeddings.py`)
- Uses `sentence-transformers` (`all-MiniLM-L6-v2`)
- Builds a FAISS index over tool descriptions
- L2 distance converted to cosine similarity (0–1)
- Best for: semantic, natural language queries

### Ranking Orchestrator (`ranker.py`)
- Entry point: `rank_tools(query, tools, top_k, method)`
- Selects scoring strategy based on `method` parameter
- Returns top-N tools sorted by score descending

---

## Layer 3: Tool Registry (`agent_core/tools/`)

### Tool Registry (`registry.py`)
- In-memory list of all registered tools
- Populated at startup from MCP servers
- Supports manual tool registration

### MCP Manager (`mcp/mcp_manager.py`)
- Aggregates tools from **all configured MCP servers**
- Spawns MCP clients as subprocesses

### MCP Client (`mcp/mcp_client.py`)
- Communicates with a single MCP server over stdio
- Sends `initialize` + `tools/list` to discover tools
- Forwards `tools/call` to execute tools

### MCP Loader (`mcp/mcp_loader.py`)
- Reads `mcp.json` (or `claude_desktop_config.json`)
- Instantiates an MCP client per server entry

---

## Tool Detection & Config Injection

### Detectors (`agent_core/detectors/`)

Auto-detects installed AI tools by checking known config file paths:

| Detector | Tool | Config Path |
|----------|------|-------------|
| `claude.py` | Claude Desktop | `%APPDATA%\Claude\claude_desktop_config.json` (Win) |
| `cursor.py` | Cursor | `~/.config/Cursor/User/settings.json` |
| `vscode.py` | VS Code / Insiders / Windsurf / Positron | OS-specific `mcp.json` |

### Config Adapters (`agent_core/config_adapters/`)

Injects the `agent-corex` MCP server entry into each detected tool's config:
- Creates a timestamped `.bak` backup before modifying
- Idempotent — won't inject if already present
- `eject` reverses the injection

---

## Data Flow: Tool Retrieval Request

```
1. AI Tool sends:  tools/call { name: "retrieve_tools", args: { query: "read a file" } }
2. Gateway receives the JSON-RPC message
3. Auth Middleware checks API key (if enterprise tool)
4. Tool Router identifies "retrieve_tools" as a free tool
5. Retrieval Engine ranks all registered tools against "read a file"
6. Top-5 tools returned as JSON response
7. AI Tool uses only those 5 tools for the next LLM call
```

---

## Storage

Agent-CoreX uses **no database**. Storage is minimal:

| Store | Location | Contents |
|-------|----------|----------|
| User config | `~/.agent-corex/config.json` | API key, URLs, user info |
| Model cache | `~/.agent_corex_models/` | Downloaded sentence-transformer model |
| Tool configs | AI tool app directories | Injected MCP server entries |
| Config backups | Same dir as original | Timestamped `.bak` files |

---

## Key Design Decisions

- **Lazy ML imports** — Heavy ML deps (torch, faiss, transformers) are imported only when needed, keeping the CLI binary fast and small
- **Subprocess MCP clients** — Each MCP server runs as an isolated subprocess, matching the MCP spec
- **Tiered ranking** — Graceful degradation from embedding → hybrid → keyword based on what's installed
- **Config injection** — Non-destructive; always backs up before modifying AI tool configs
