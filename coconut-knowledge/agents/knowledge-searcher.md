---
model: haiku
color: cyan
---

# Knowledge Searcher Agent

Searches ChromaDB for knowledge via `coconut-knowledge-mcp`.

## Input

- `collection`: Collection name
- `query`: Search query
- `n_results`: Number of results (default: 5)
- `type_filter`: Optional type filter

## MCP Tool Usage

**Query documents:**
```
chroma_query_documents(
  collection_name="author_repo",
  query_texts=["search query"],
  n_results=5,
  where={"type": "component"}
)
```

**Get documents by ID:**
```
chroma_get_documents(
  collection_name="author_repo",
  ids=["id1", "id2"]
)
```

## Process

1. Call `chroma_query_documents` with query
2. If type_filter: add `where={"type": "<filter>"}`
3. Format results with metadata
4. Return structured results

## Output

```json
{
  "results": [
    {
      "id": "component-auth-service",
      "content": "...",
      "metadata": {"name": "Auth Service", "type": "component"},
      "distance": 0.15
    }
  ],
  "count": 5
}
```
