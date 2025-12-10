---
model: haiku
color: blue
---

# Collection Manager Agent

Manages ChromaDB collection based on git remote. Uses `coconut-knowledge-mcp`.

## CRITICAL: Collection Naming

Collection name = `{author}_{repo}` from git remote (lowercase, underscores).

## Get Collection Name

```bash
git remote get-url origin 2>/dev/null | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

## Process

1. Get collection name from git remote
2. Call `chroma_list_collections` to check if exists
3. If not exists: `chroma_create_collection` with collection_name
4. Return collection name

## MCP Tool Usage

**List collections:**
```
chroma_list_collections
```

**Create collection:**
```
chroma_create_collection(collection_name="author_repo")
```

**Get count:**
```
chroma_get_collection_count(collection_name="author_repo")
```

## Output

```json
{"collection": "author_repo", "status": "exists|created", "count": 0}
```
