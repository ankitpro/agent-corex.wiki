# Retrieval Engine

The retrieval engine is the core of Agent-CoreX. It ranks tools by relevance to a natural language query and returns the top-N most relevant ones.

---

## Why Tool Retrieval?

When an AI agent has access to hundreds of MCP tools, passing all tool definitions in every LLM call wastes tokens and degrades accuracy. The retrieval engine solves this by selecting only the tools most likely to be useful for the current query.

| Without Agent-CoreX | With Agent-CoreX |
|---------------------|-----------------|
| All 200+ tools in context | Top 5 relevant tools |
| High token usage | 50–75% fewer tokens |
| Slower inference | 3–5x faster |
| Higher API costs | 68% cost reduction |
| Tool confusion | 92% precision |

---

## Ranking Modes

### 1. Keyword Scoring

**How it works:**
1. Tokenize the query into individual words
2. Tokenize each tool's name + description
3. Calculate word overlap percentage
4. Rank tools by overlap score

**Pros:** No ML required, always available, very fast
**Cons:** Misses synonyms and semantic meaning
**Use when:** Fast lookups, simple queries, binary/no ML environment

```bash
agent-corex retrieve "read file" --method keyword
```

---

### 2. Hybrid Scoring (Recommended)

**How it works:**
- Combines keyword and embedding scores with fixed weights:
  - **30% keyword score**
  - **70% embedding score**
- Falls back to keyword-only if the embedding model is unavailable

**Pros:** Best balance of speed and accuracy
**Cons:** Requires embedding model on first run (~80MB download)
**Use when:** Default — suitable for all production use cases

```bash
agent-corex retrieve "search the web for news" --method hybrid
```

---

### 3. Embedding Scoring

**How it works:**
1. Load `sentence-transformers` model (`all-MiniLM-L6-v2`)
2. Embed all tool descriptions into a FAISS vector index
3. Embed the query using the same model
4. Perform L2 nearest-neighbor search in FAISS
5. Convert L2 distance to cosine similarity (0–1)
6. Return top-N tools by similarity score

**Pros:** Highest accuracy, handles synonyms and paraphrases
**Cons:** Requires ML dependencies, slight latency on first call (model load)
**Use when:** Complex semantic queries, maximum precision required

```bash
agent-corex retrieve "retrieve information from the internet" --method embedding
```

---

## Scoring Details

### Keyword Score Formula

```
score = (overlapping_tokens) / (total_query_tokens)
```

Tokens are lowercased and stripped of punctuation. Stop words are not removed (keeps it simple and predictable).

### Embedding Score Formula

```
similarity = 1 - (L2_distance / max_L2_distance)
```

Normalized to [0, 1] range. Higher = more similar.

### Hybrid Score Formula

```
hybrid_score = 0.3 * keyword_score + 0.7 * embedding_score
```

---

## Python API

You can use the retrieval engine directly in Python:

```python
from agent_core.retrieval.ranker import rank_tools

tools = [
    {"name": "read_file", "description": "Read the contents of a file from disk"},
    {"name": "write_file", "description": "Write content to a file on disk"},
    {"name": "web_search", "description": "Search the web for information"},
    {"name": "git_commit", "description": "Create a git commit with a message"},
    {"name": "list_directory", "description": "List files in a directory"},
]

# Retrieve top 3 tools for a query
results = rank_tools(
    query="read a configuration file",
    tools=tools,
    top_k=3,
    method="hybrid"  # "keyword", "hybrid", or "embedding"
)

for tool in results:
    print(f"{tool['name']}: {tool['score']:.3f}")
# read_file: 0.941
# list_directory: 0.712
# write_file: 0.634
```

---

## REST API

```bash
curl "http://localhost:8000/retrieve_tools?query=read+a+file&top_k=5&method=hybrid"
```

See [REST API](REST-API) for full details.

---

## MCP Tool

When integrated with Claude/Cursor/VS Code, the retrieval engine is exposed as the `retrieve_tools` MCP tool:

```
Tool: retrieve_tools
Arguments:
  - query (string, required): Natural language description of what you need
  - top_k (integer, optional, default: 5): Number of tools to return
  - method (string, optional, default: hybrid): Ranking method
```

---

## Performance Benchmarks

| Method | Latency (100 tools) | Precision (top-5) |
|--------|--------------------|--------------------|
| Keyword | < 1 ms | ~70% |
| Hybrid | ~10 ms | ~92% |
| Embedding | ~50 ms (after warmup) | ~95% |

> First call with embedding/hybrid may take 2–5 seconds to load the model into memory. Subsequent calls are fast.

---

## Model Details

| Property | Value |
|----------|-------|
| Model | `all-MiniLM-L6-v2` |
| Framework | `sentence-transformers` |
| Vector index | FAISS (L2) |
| Embedding dimensions | 384 |
| Model size | ~80 MB |
| Cache location | `~/.agent_corex_models/` |
