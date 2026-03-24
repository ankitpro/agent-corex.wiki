# Contributing

Thank you for contributing to Agent-CoreX! This guide covers the development setup, code style, and PR process.

---

## Development Setup

```bash
# Clone the repo
git clone https://github.com/ankitpro/agent-corex.git
cd agent-corex

# Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# Install in editable mode with dev dependencies
pip install -e ".[dev]"

# Verify setup
agent-corex version
pytest tests/ -v
```

---

## Project Structure

```
agent-corex/
├── agent_core/         # Main Python package
│   ├── api/            # FastAPI REST server
│   ├── cli/            # Typer CLI (30+ commands)
│   ├── gateway/        # MCP stdio gateway
│   ├── retrieval/      # Tool ranking engine
│   ├── tools/          # Tool registry + MCP clients
│   ├── detectors/      # AI tool detection
│   └── config_adapters/# Config injection
├── tests/              # Test suite
├── docs/               # Jekyll documentation
├── examples/           # Usage examples
└── config/             # Example MCP config
```

---

## Code Style

Agent-CoreX enforces consistent style using automated tools.

### Formatter: Black

```bash
black agent_core/ tests/
```

- Line length: **100 characters**
- All code must be Black-formatted before merging

### Linter: Flake8

```bash
flake8 agent_core/ tests/
```

- Max line length: 100
- No unused imports

### Type Checker: MyPy

```bash
mypy agent_core/
```

- Strict mode enabled
- All public functions must have type annotations

### Fast Linter: Ruff

```bash
ruff check agent_core/
```

---

## Running Tests

```bash
# All tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=agent_core --cov-report=term-missing

# Single file
pytest tests/test_retrieval.py -v
```

Tests must pass on Python 3.8–3.12 and all three OSes (Linux, macOS, Windows).

---

## Making Changes

### 1. Create a Branch

```bash
git checkout -b feature/my-feature
# or
git checkout -b fix/my-bug-fix
```

### 2. Write Code + Tests

- Add tests for any new functionality
- Keep functions focused and small
- Use type annotations on all public functions
- Lazy-import heavy ML dependencies (see `agent_core/__init__.py`)

### 3. Check Everything

```bash
black agent_core/ tests/
flake8 agent_core/ tests/
mypy agent_core/
pytest tests/ -v
```

### 4. Commit

```bash
git add .
git commit -m "feat: add my new feature"
```

**Commit message convention:**
- `feat:` — New feature
- `fix:` — Bug fix
- `docs:` — Documentation changes
- `test:` — Test changes
- `refactor:` — Code refactoring
- `chore:` — Maintenance tasks

### 5. Open a Pull Request

- Push your branch and open a PR against `main`
- Describe what the PR does and why
- Reference any related issues
- Ensure all CI checks pass

---

## Adding a New CLI Command

Commands are defined in `agent_core/cli/main.py` using Typer:

```python
@app.command()
def my_command(
    name: str = typer.Argument(..., help="Name of the thing"),
    verbose: bool = typer.Option(False, "--verbose", "-v", help="Verbose output"),
):
    """Short description of what this command does."""
    # Implementation
    typer.echo(f"Hello, {name}!")
```

---

## Adding a New MCP Tool

1. Define the tool in `agent_core/tools/registry.py`
2. Implement the handler in `agent_core/gateway/tool_router.py`
3. Decide if it's free or enterprise (requires API key)
4. Add tests in `tests/test_mcp.py`

---

## Adding a New AI Tool Detector

1. Create `agent_core/detectors/mytool.py` extending `BaseDetector`
2. Implement `detect()` to find the tool's config file path
3. Create `agent_core/config_adapters/mytool.py` extending `BaseAdapter`
4. Implement `inject()` and `eject()` for config modification
5. Register in `agent_core/cli/main.py` detect/init/eject commands

---

## Release Process

Releases are managed via GitHub Actions:

1. Update version in `pyproject.toml`
2. Push a version tag: `git tag v1.2.0 && git push --tags`
3. CI automatically: builds binaries → publishes to PyPI → updates Homebrew tap → creates GitHub release

---

## Getting Help

- Open an [issue](https://github.com/ankitpro/agent-corex/issues) for bugs or feature requests
- Check existing issues before opening a new one
- For questions, use the Discussions tab
