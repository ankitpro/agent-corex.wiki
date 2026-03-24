# Agent-CoreX Wiki

Welcome to the **Agent-CoreX** wiki — the production-ready MCP tool retrieval engine for AI agents.

## What is Agent-CoreX?

Agent-CoreX solves a critical problem in LLM systems: when you have hundreds of MCP tools, how do you select the right few without blowing up the context window?

**Agent-CoreX intelligently retrieves only the most relevant tools for each query — in milliseconds.**

| Metric | Result |
|--------|--------|
| Context token reduction | 50–75% |
| Inference speed improvement | 3–5x |
| API cost reduction | 68% per query |
| Top-5 tool selection precision | 92% |

---

## How It Works

```
AI Tool (Claude / Cursor / VS Code)
         │  stdio
         ▼
  agent-corex serve        ← MCP Gateway (JSON-RPC 2.0)
         │
  Tool Router + Auth       ← Enterprise gating
         │
  Retrieval Engine         ← Hybrid semantic + keyword ranking
         │
  Tool Registry            ← Aggregated from all MCP servers
         │
  External MCP Servers     ← Your tools (filesystem, git, browser, etc.)
```

**Ranking is tiered:**
- **Keyword** — Fast, no ML required
- **Hybrid** (recommended) — 30% keyword + 70% embedding score
- **Embedding** — Maximum accuracy via `sentence-transformers` + FAISS

---

## Supported AI Tools

- Claude Desktop
- Cursor
- VS Code / VS Code Insiders / Windsurf / Positron

---

## Quick Start

```bash
# 1. Install
pip install agent-corex

# 2. Login
agent-corex login --key acx_your_key

# 3. Detect installed AI tools
agent-corex detect

# 4. Inject agent-corex into all detected tools
agent-corex init

# 5. Verify
agent-corex status
```

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Homebrew, binary, and pip installation |
| [Architecture](Architecture) | System design and data flow |
| [CLI Reference](CLI-Reference) | All 30+ CLI commands |
| [MCP Setup](MCP-Setup) | Connecting to Claude, Cursor, VS Code |
| [REST API](REST-API) | API endpoints reference |
| [Configuration](Configuration) | Config files and environment variables |
| [Retrieval Engine](Retrieval-Engine) | How tool ranking works |
| [Authentication](Authentication) | API keys and enterprise gating |
| [Deployment](Deployment) | Docker and Kubernetes |
| [Testing](Testing) | Running tests and CI/CD |
| [Contributing](Contributing) | Development setup and guidelines |

---

## Installation Methods

### Homebrew (macOS/Linux)
```bash
brew tap ankitpro/agent-corex
brew install agent-corex
```

### Binary (no Python required)
```bash
# macOS arm64
curl -fsSL https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-macos-arm64 \
  -o /usr/local/bin/agent-corex && chmod +x /usr/local/bin/agent-corex

# Linux x86_64
curl -fsSL https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-linux-x86_64 \
  -o /usr/local/bin/agent-corex && chmod +x /usr/local/bin/agent-corex
```

### pip
```bash
pip install agent-corex
```

---

## Links

- [GitHub Repository](https://github.com/ankitpro/agent-corex)
- [PyPI Package](https://pypi.org/project/agent-corex)
- [Website](https://www.agent-corex.com)
- [Issue Tracker](https://github.com/ankitpro/agent-corex/issues)
