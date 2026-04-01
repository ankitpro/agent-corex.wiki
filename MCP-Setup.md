# MCP Setup

Agent-CoreX integrates with AI tools via the Model Context Protocol (MCP). This page explains how to connect it to Claude Desktop, Cursor, and VS Code.

---

## How Integration Works

When you run `agent-corex init`, it:

1. Detects which AI tools are installed on your system
2. Creates a backup of each tool's config file
3. Injects an `agent-corex` MCP server entry into each config
4. The AI tool automatically launches `agent-corex serve` when it starts

From that point, the AI tool routes all tool discovery through agent-corex, which retrieves only the most relevant tools per query.

---

## Automatic Setup (Recommended)

```bash
# Detect installed tools
agent-corex detect

# Inject into all detected tools
agent-corex init

# Verify
agent-corex status
```

> **Using uvx?** `agent-corex init` injects the binary path. If you run agent-corex via `uvx` only (no global install), use the [manual uvx config](#manual-setup--uvx) below instead.

---

## Manual Setup

If auto-detection doesn't work, manually add the following to each tool's config.

### Claude Desktop

**Config file locations:**

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

**Add to config:**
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

Restart Claude Desktop after saving.

---

### Cursor

**Config file locations:**

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Cursor\User\settings.json` |
| macOS | `~/Library/Application Support/Cursor/User/settings.json` |
| Linux | `~/.config/Cursor/User/settings.json` |

**Add to config:**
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

---

### VS Code

**Config file locations:**

| Variant | OS | Path |
|---------|-----|------|
| VS Code | Windows | `%APPDATA%\Code\User\mcp.json` |
| VS Code | macOS | `~/Library/Application Support/Code/User/mcp.json` |
| VS Code | Linux | `~/.config/Code/User/mcp.json` |
| VS Code Insiders | macOS | `~/Library/Application Support/Code - Insiders/User/mcp.json` |
| Windsurf | macOS | `~/Library/Application Support/Windsurf/User/mcp.json` |

**Add to config:**
```json
{
  "servers": {
    "agent-corex": {
      "type": "stdio",
      "command": "agent-corex",
      "args": ["serve"]
    }
  }
}
```

---

## Configuring MCP Servers

Agent-CoreX aggregates tools from external MCP servers defined in `config/mcp.json`.

**Example `mcp.json`:**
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
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token"
      }
    }
  }
}
```

Install additional MCP servers from the registry:
```bash
agent-corex registry        # Browse available servers
agent-corex install-mcp filesystem
agent-corex install-mcp memory
```

---

## Verifying the Connection

After setup, verify everything is working:

```bash
# Check injection status
agent-corex status

# Full health check
agent-corex doctor

# Test tool retrieval
agent-corex retrieve "read a file"
```

In your AI tool, you should now see `agent-corex` as an available MCP server, and `retrieve_tools` as an available tool.

---

---

## Manual Setup — uvx

If you use [uv](https://docs.astral.sh/uv/) and want your AI tool to launch agent-corex via `uvx` (no global install required):

### Claude Desktop

**Config file locations:**

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

**Add to config:**
```json
{
  "mcpServers": {
    "agent-corex": {
      "command": "uvx",
      "args": ["agent-corex", "serve"]
    }
  }
}
```

### Cursor

**Config file locations:**

| OS | Path |
|----|------|
| Windows | `%APPDATA%\Cursor\User\settings.json` |
| macOS | `~/Library/Application Support/Cursor/User/settings.json` |
| Linux | `~/.config/Cursor/User/settings.json` |

**Add to config:**
```json
{
  "mcpServers": {
    "agent-corex": {
      "command": "uvx",
      "args": ["agent-corex", "serve"]
    }
  }
}
```

### VS Code

**Add to `settings.json`:**
```json
{
  "mcp": {
    "servers": {
      "agent-corex": {
        "type": "stdio",
        "command": "uvx",
        "args": ["agent-corex", "serve"]
      }
    }
  }
}
```

**Pin to a specific version:**
```json
"args": ["agent-corex@1.8.0", "serve"]
```

> `uvx` must be on your system PATH. If the AI tool can't find it, use the absolute path (e.g. `/Users/you/.local/bin/uvx`).

---

## Removing the Integration

```bash
# Remove from all tools
agent-corex eject --yes

# Remove from a specific tool
agent-corex eject --tool claude
agent-corex eject --tool cursor
agent-corex eject --tool vscode
```

Config backups (`.bak` files) are preserved in the original config directory.
