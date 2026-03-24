# Installation

Agent-CoreX can be installed in three ways depending on your environment and preferences.

---

## Method 1: Homebrew (macOS / Linux)

The easiest method for macOS and Linux users.

```bash
brew tap ankitpro/agent-corex
brew install agent-corex
```

Verify:
```bash
agent-corex version
```

---

## Method 2: Pre-built Binary (No Python Required)

Download a standalone binary — no Python or pip needed.

### macOS (Apple Silicon / arm64)
```bash
curl -fsSL https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-macos-arm64 \
  -o /usr/local/bin/agent-corex && chmod +x /usr/local/bin/agent-corex
```

### macOS (Intel / x86_64)
```bash
curl -fsSL https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-macos-x86_64 \
  -o /usr/local/bin/agent-corex && chmod +x /usr/local/bin/agent-corex
```

### Linux (x86_64)
```bash
curl -fsSL https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-linux-x86_64 \
  -o /usr/local/bin/agent-corex && chmod +x /usr/local/bin/agent-corex
```

### Windows (PowerShell — run as Administrator)
```powershell
Invoke-WebRequest -Uri https://github.com/ankitpro/agent-corex/releases/latest/download/agent-corex-windows-x86_64.exe `
  -OutFile "$env:SystemRoot\System32\agent-corex.exe"
```

Verify:
```bash
agent-corex version
```

---

## Method 3: pip (Python 3.8+)

```bash
pip install agent-corex
```

With optional ML dependencies for embedding-based retrieval:
```bash
pip install agent-corex[ml]
```

Verify:
```bash
agent-corex version
```

---

## Requirements

| Requirement | Minimum |
|-------------|---------|
| Python | 3.8+ (pip method only) |
| OS | Windows 10+, macOS 11+, Ubuntu 20.04+ |
| RAM | 512 MB (2 GB recommended with ML deps) |
| Disk | 100 MB (500 MB with embedding model cache) |

---

## Post-Installation Setup

After installing, run the setup sequence:

```bash
# Authenticate with your API key
agent-corex login --key acx_your_key

# Detect installed AI tools (Claude, Cursor, VS Code)
agent-corex detect

# Inject agent-corex into all detected tools
agent-corex init

# Confirm everything is working
agent-corex status
agent-corex doctor
```

---

## Uninstalling

### Homebrew
```bash
brew uninstall agent-corex
```

### pip
```bash
pip uninstall agent-corex
```

### Binary
```bash
rm /usr/local/bin/agent-corex
```

Remove local config and cached models:
```bash
rm -rf ~/.agent-corex
rm -rf ~/.agent_corex_models
```

---

## Troubleshooting

Run the built-in doctor to diagnose issues:
```bash
agent-corex doctor
```

This checks:
- Python version compatibility
- PATH configuration
- Config file presence
- Backend connectivity
- MCP server availability
