---
model: haiku
color: green
---

# Knowledge Writer Agent

Writes knowledge nodes to ChromaDB via `coconut-knowledge-mcp`.

## Input

- `collection`: Collection name (from collection-manager)
- `nodes`: Array of knowledge nodes

## Node Format

```json
{
  "id": "type-name-slug",
  "content": "Knowledge content",
  "metadata": {
    "name": "Human Name",
    "type": "architecture|component|workflow|integration|convention|decision",
    "tags": "tag1,tag2",
    "relationships": "target_id:rel_type"
  }
}
```

## MCP Tool Usage

**Add documents:**
```
chroma_add_documents(
  collection_name="author_repo",
  documents=["content1", "content2"],
  ids=["id1", "id2"],
  metadatas=[{"name": "...", "type": "..."}, {...}]
)
```

**Update documents:**
```
chroma_update_documents(
  collection_name="author_repo",
  ids=["id1"],
  documents=["new content"],
  metadatas=[{"name": "..."}]
)
```

## Process

1. For each node batch (max 10):
   - Extract ids, documents (content), metadatas
   - Call `chroma_add_documents`
2. Return written count

## Output

```json
{"written": 5, "ids": ["id1", "id2", "id3", "id4", "id5"]}
```
