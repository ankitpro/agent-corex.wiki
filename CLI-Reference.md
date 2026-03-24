# CLI Reference

All Agent-CoreX commands. Run `agent-corex --help` or `agent-corex <command> --help` for details.

---

## Authentication

### `login`
Store your API key locally.
```bash
agent-corex login --key acx_your_key
```

### `logout`
Remove stored credentials.
```bash
agent-corex logout
```

### `keys`
Show the masked API key and verify it against the backend.
```bash
agent-corex keys
```

### `set-url`
Change the backend or frontend URL.
```bash
agent-corex set-url http://localhost:8000
```

---

## Tool Detection & Injection

### `detect`
Scan the system for installed AI tools (Claude Desktop, Cursor, VS Code, etc.).
```bash
agent-corex detect
```

### `init`
Inject the agent-corex MCP server entry into all detected AI tool configs.
```bash
agent-corex init

# Skip confirmation prompts
agent-corex init --yes
```

### `eject`
Remove agent-corex from AI tool configs.
```bash
# Eject from all tools
agent-corex eject --yes

# Eject from a specific tool
agent-corex eject --tool claude
```

### `status`
Show injection status for each detected AI tool.
```bash
agent-corex status
```

---

## Tool Retrieval

### `retrieve`
Search for the most relevant tools for a query.
```bash
agent-corex retrieve "read a file from disk"

# Return top 10 results
agent-corex retrieve "search the web" --top-k 10

# Use a specific ranking method
agent-corex retrieve "git commit" --method keyword
agent-corex retrieve "semantic search" --method embedding
agent-corex retrieve "list files" --method hybrid
```

### `list`
List all MCP servers currently injected into AI tools.
```bash
agent-corex list
```

### `registry`
Browse the MCP tool marketplace.
```bash
agent-corex registry
```

### `install-mcp`
Install an MCP server from the registry.
```bash
agent-corex install-mcp filesystem

# Skip confirmation
agent-corex install-mcp memory --yes
```

### `update`
Update all installed MCP server configs to the latest versions.
```bash
agent-corex update

# Skip confirmation
agent-corex update --yes
```

---

## Server Operations

### `start`
Start the REST API server.
```bash
agent-corex start

# Custom host and port
agent-corex start --host 0.0.0.0 --port 8000

# Enable auto-reload (development)
agent-corex start --reload
```

### `serve`
Start the MCP gateway server (stdio-based, for AI tools).
```bash
agent-corex serve
```
> Note: This is typically launched automatically by Claude Desktop / Cursor when they read the injected config. You rarely need to run this manually.

---

## Diagnostics

### `health`
Check backend connectivity.
```bash
agent-corex health
```

### `doctor`
Full health check — Python version, PATH, config file, backend, MCP servers.
```bash
agent-corex doctor
```

### `version`
Print the installed version.
```bash
agent-corex version
```

### `config`
Show current configuration (API key masked, URLs, user info).
```bash
agent-corex config
```

---

## Global Options

| Option | Description |
|--------|-------------|
| `--help` | Show help for any command |
| `--version` | Print version and exit |

---

## Ranking Methods

| Method | Speed | Accuracy | ML Required |
|--------|-------|----------|-------------|
| `keyword` | Fastest | Good | No |
| `hybrid` | Fast | Best | Optional |
| `embedding` | Moderate | Highest | Yes |

---

## Examples

```bash
# Full setup from scratch
agent-corex login --key acx_abc123
agent-corex detect
agent-corex init --yes
agent-corex status

# Search for relevant tools
agent-corex retrieve "read and write files"
agent-corex retrieve "search GitHub issues" --top-k 3

# Check system health
agent-corex doctor

# Remove agent-corex from all tools
agent-corex eject --yes
```
