# Testing

Agent-CoreX uses pytest for unit and integration tests, with CI/CD running across multiple OS and Python versions.

---

## Running Tests

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run all tests
pytest tests/ -v

# Run with coverage report
pytest tests/ --cov=agent_core --cov-report=html

# Run a specific test file
pytest tests/test_retrieval.py -v

# Run a specific test
pytest tests/test_retrieval.py::TestRanker::test_basic_retrieval -v
```

---

## Test Suites

### `test_retrieval.py` — Retrieval Engine

Tests the ranking and scoring logic.

**Test classes:**
- `TestRanker` — Tests `rank_tools()` with all three methods
- `TestScorer` — Tests keyword overlap scoring
- `TestHybridScorer` — Tests hybrid score combination

**Example tests:**
- Basic retrieval returns correct number of tools
- Top result is most relevant
- Keyword method works without ML deps
- Hybrid method falls back gracefully
- Score is normalized between 0 and 1

---

### `test_mcp.py` — MCP Integration

Tests the MCP client and manager.

**Test classes:**
- `TestMCPManager` — Tests aggregation of tools from multiple servers
- `TestMCPClient` — Tests subprocess-based MCP communication

**Example tests:**
- MCP manager aggregates tools from all servers
- MCP client sends correct JSON-RPC messages
- Tool execution returns expected results
- Error handling for unavailable servers

---

### `test_api.py` — REST API

Tests the FastAPI endpoints.

**Example tests:**
- `GET /health` returns `{"status": "ok"}`
- `GET /tools` returns a list of tool objects
- `GET /retrieve_tools?query=...` returns ranked results
- Missing `query` parameter returns 422
- Invalid `method` parameter returns 400

---

## Coverage

Coverage target: **80%**

Generate HTML coverage report:
```bash
pytest tests/ --cov=agent_core --cov-report=html
open htmlcov/index.html
```

---

## CI/CD Matrix

Tests run automatically on GitHub Actions for every push and pull request:

**OS matrix:** Ubuntu (latest), macOS (latest), Windows (latest)

**Python matrix:** 3.8, 3.9, 3.10, 3.11, 3.12

**Steps per run:**
1. Install dependencies
2. Run linter (flake8)
3. Check formatting (black --check)
4. Type check (mypy)
5. Run tests with coverage
6. Upload coverage to Codecov

---

## Code Quality Tools

```bash
# Format code
black agent_core/ tests/

# Lint
flake8 agent_core/ tests/

# Type check
mypy agent_core/

# Fast linter
ruff check agent_core/
```

**Config (from `pyproject.toml`):**
- Black line length: 100
- Flake8 max line length: 100
- MyPy strict mode: enabled

---

## Writing Tests

When contributing new features, include tests in the appropriate file:

```python
import pytest
from agent_core.retrieval.ranker import rank_tools

class TestMyFeature:
    def test_basic_case(self):
        tools = [
            {"name": "read_file", "description": "Read a file"},
            {"name": "write_file", "description": "Write to a file"},
        ]
        results = rank_tools("read content", tools, top_k=1, method="keyword")
        assert len(results) == 1
        assert results[0]["name"] == "read_file"

    def test_empty_tools(self):
        results = rank_tools("any query", [], top_k=5, method="keyword")
        assert results == []
```
