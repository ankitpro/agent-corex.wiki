# Authentication

Agent-CoreX uses API key-based authentication to gate access to enterprise tools.

---

## API Key Format

All Agent-CoreX API keys follow this format:

```
acx_<random_string>
```

- Must start with `acx_`
- Minimum 8 characters total
- Example: `acx_abc123xyz`

---

## Storing Your API Key

```bash
agent-corex login --key acx_your_key
```

The key is stored in `~/.agent-corex/config.json` with restricted file permissions (`chmod 0700` on Unix).

To verify the stored key:
```bash
agent-corex keys
```

To remove credentials:
```bash
agent-corex logout
```

---

## Tool Access Tiers

Agent-CoreX gates tool access based on authentication:

### Free Tools (No API Key Required)

These tools are available to all users without authentication:

| Tool | Description |
|------|-------------|
| `retrieve_tools` | Search and rank tools by query |
| `list_mcp_servers` | List configured MCP servers |

### Enterprise Tools (API Key Required)

These tools require a valid API key:

| Tool | Description |
|------|-------------|
| `github_search` | Search GitHub repositories and issues |
| `web_search` | Search the web for information |

If an enterprise tool is called without a valid API key, the gateway returns:

```json
{
  "error": {
    "code": -32001,
    "message": "AUTH_REQUIRED: This tool requires an enterprise API key. Run: agent-corex login --key <your-key>"
  }
}
```

---

## How Authentication Works

The `auth_middleware.py` in the gateway checks API keys for enterprise tools:

1. AI tool calls `tools/call` with an enterprise tool name
2. Gateway's `check_auth()` reads the API key from `~/.agent-corex/config.json`
3. Key is validated against the backend
4. If valid: tool executes
5. If invalid or missing: `AUTH_REQUIRED` error is returned

Free tools skip the auth check entirely.

---

## Backend Connectivity

The API key is verified against the backend server (default: `http://localhost:8000`).

Check backend connectivity:
```bash
agent-corex health
```

Change the backend URL:
```bash
agent-corex set-url https://api.agent-corex.com
```

---

## Security Notes

- API keys are stored locally only — never transmitted in plaintext
- The `~/.agent-corex/` directory has `0700` permissions (owner read/write/execute only) on Unix
- Config backups created during `init`/`eject` do not contain API keys
- API keys are masked when displayed via `agent-corex keys` or `agent-corex config`
