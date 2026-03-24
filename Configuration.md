# Configuration

Agent-CoreX uses a minimal configuration system based on JSON files. No database or complex setup required.

---

## User Config (`~/.agent-corex/config.json`)

Created automatically when you run `agent-corex login`. Stores credentials and server URLs.

**Location:**

| OS | Path |
|----|------|
| Windows | `%USERPROFILE%\.agent-corex\config.json` |
| macOS / Linux | `~/.agent-corex/config.json` |

**Structure:**
```json
{
  "api_key": "acx_your_key_here",
  "base_url": "http://localhost:8000",
  "frontend_url": "http://localhost:5173",
  "user": {
    "user_id": "usr_abc123",
    "name": "Your Name"
  }
}
```

**Permissions:** The `~/.agent-corex/` directory is created with `chmod 0700` (owner-only access) on Unix systems.

---

## MCP Servers Config (`config/mcp.json`)

Defines which external MCP servers agent-corex aggregates tools from.

**Structure:**
```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "./workspace"],
      "env": {
        "OPTIONAL_ENV_VAR": "value"
      }
    }
  }
}
```

**Example with multiple servers:**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "./workspace"]
    },
    "memory": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-memory"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git"]
    },
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token"
      }
    },
    "brave-search": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your_brave_key"
      }
    }
  }
}
```

---

## Environment Variables

No environment variables are required for basic operation. Optional variables:

| Variable | Purpose | Default |
|----------|---------|---------|
| `AGENT_COREX_CONFIG` | Override config file path | `~/.agent-corex/config.json` |
| `MCP_CONFIG` | Override MCP servers config path | `./config/mcp.json` |
| `LOG_LEVEL` | Logging verbosity (`debug`, `info`, `warning`, `error`) | `info` |
| `PYTHONPATH` | Python module resolution path | (auto) |

---

## AI Tool Config Files (Injected by `agent-corex init`)

Agent-CoreX injects itself into AI tool configs. These are the files it modifies:

### Claude Desktop

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |

**Injected entry:**
```json
{
  "mcpServers": {
    "agent-corex": {
      "command": "agent-corex",
      "args": ["serve"]
    }
  }
}
```

### Cursor

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Cursor\User\settings.json` |
| macOS | `~/Library/Application Support/Cursor/User/settings.json` |
| Linux | `~/.config/Cursor/User/settings.json` |

### VS Code

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Code\User\mcp.json` |
| macOS | `~/Library/Application Support/Code/User/mcp.json` |
| Linux | `~/.config/Code/User/mcp.json` |

---

## Config Backups

Before modifying any AI tool config, agent-corex creates a timestamped backup:

```
claude_desktop_config.json.bak.20240315_143022
```

Backups are stored in the same directory as the original file. They are preserved even after `eject`.

---

## CLI Config Commands

```bash
# View current config (API key masked)
agent-corex config

# Update API key
agent-corex login --key acx_new_key

# Update backend URL
agent-corex set-url http://my-server:8000

# Remove all credentials
agent-corex logout
```

---

## Model Cache

The sentence-transformers embedding model (`all-MiniLM-L6-v2`) is downloaded and cached on first use:

| OS | Cache Path |
|----|-----------|
| All | `~/.agent_corex_models/` |

The model is ~80MB. It is only downloaded when using `hybrid` or `embedding` ranking methods.
