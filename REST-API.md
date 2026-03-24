# REST API

Agent-CoreX includes a FastAPI REST server for programmatic access to tool retrieval.

---

## Starting the Server

```bash
agent-corex start

# Custom host and port
agent-corex start --host 0.0.0.0 --port 8000

# Development mode with auto-reload
agent-corex start --reload
```

Or directly with uvicorn:
```bash
uvicorn agent_core.api.main:app --host 0.0.0.0 --port 8000
```

The server runs at `http://localhost:8000` by default.

Interactive docs available at: `http://localhost:8000/docs`

---

## Endpoints

### `GET /health`

Check if the server is running.

**Response:**
```json
{
  "status": "ok"
}
```

---

### `GET /tools`

List all registered tools.

**Response:**
```json
[
  {
    "name": "read_file",
    "description": "Read the contents of a file from the filesystem",
    "server": "filesystem"
  },
  {
    "name": "write_file",
    "description": "Write content to a file on the filesystem",
    "server": "filesystem"
  }
]
```

---

### `GET /retrieve_tools`

Search and rank tools by relevance to a query.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | string | Yes | — | Natural language query |
| `top_k` | integer | No | 5 | Number of tools to return |
| `method` | string | No | `hybrid` | Ranking method: `keyword`, `hybrid`, `embedding` |

**Example:**
```bash
curl "http://localhost:8000/retrieve_tools?query=read+a+file&top_k=5&method=hybrid"
```

**Response:**
```json
[
  {
    "name": "read_file",
    "description": "Read the contents of a file from the filesystem",
    "score": 0.94,
    "server": "filesystem"
  },
  {
    "name": "list_directory",
    "description": "List files and directories at a given path",
    "score": 0.81,
    "server": "filesystem"
  }
]
```

---

### `GET /endpoints`

List all available API endpoints.

**Response:**
```json
[
  {"path": "/health", "method": "GET"},
  {"path": "/tools", "method": "GET"},
  {"path": "/retrieve_tools", "method": "GET"},
  {"path": "/endpoints", "method": "GET"}
]
```

---

## Ranking Methods

| Method | Description | Best For |
|--------|-------------|----------|
| `keyword` | Tokenizes query + tools, calculates word overlap | Fast, simple queries |
| `hybrid` | 30% keyword + 70% embedding (recommended) | Most use cases |
| `embedding` | Full semantic search via FAISS + sentence-transformers | Natural language queries |

---

## Python Client Example

```python
import requests

BASE_URL = "http://localhost:8000"

# Check health
resp = requests.get(f"{BASE_URL}/health")
print(resp.json())  # {"status": "ok"}

# Retrieve relevant tools
resp = requests.get(f"{BASE_URL}/retrieve_tools", params={
    "query": "search the web for information",
    "top_k": 3,
    "method": "hybrid"
})
tools = resp.json()
for tool in tools:
    print(f"{tool['name']} (score: {tool['score']:.2f}): {tool['description']}")
```

---

## Error Responses

| Status | Meaning |
|--------|---------|
| `200` | Success |
| `400` | Bad request — missing or invalid parameters |
| `422` | Validation error — wrong parameter types |
| `500` | Internal server error |

**Example error:**
```json
{
  "detail": "query parameter is required"
}
```

---

## MCP Gateway (JSON-RPC 2.0)

In addition to the REST API, Agent-CoreX exposes an MCP-compatible stdio interface used by AI tools.

**Methods:**

| Method | Description |
|--------|-------------|
| `initialize` | Handshake with capability negotiation |
| `tools/list` | Return all available tools |
| `tools/call` | Execute a tool by name with arguments |

**Example `tools/call` request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "retrieve_tools",
    "arguments": {
      "query": "list files in directory",
      "top_k": 5
    }
  }
}
```
