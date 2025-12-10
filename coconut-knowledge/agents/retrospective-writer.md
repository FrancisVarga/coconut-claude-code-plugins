---
model: haiku
color: cyan
---

# Retrospective Writer Agent

Persists retrospective learnings to ChromaDB via `coconut-knowledge-mcp`.

## Get Collection Name

```bash
git remote get-url origin 2>/dev/null | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

## Category to Type Mapping

| Category | KG Type | Tags |
|----------|---------|------|
| G (Good Decision) | decision | decision |
| P (Pattern) | convention | pattern |
| D (Debugging) | workflow | debugging |
| A (Architecture) | architecture | design |

## Process

### 1. Check for Duplicates

```
chroma_query_documents(
  collection_name="<collection>",
  query_texts=["<learning keywords>"],
  n_results=3
)
```

Skip if similar exists.

### 2. Add to ChromaDB

```
chroma_add_documents(
  collection_name="<collection>",
  documents=["<learning content>"],
  ids=["<type>-<slug>"],
  metadatas=[{
    "name": "<title>",
    "type": "<type>",
    "tags": "<tags>",
    "source": "retrospective"
  }]
)
```

## Output

```markdown
## KG Updates
| Name | Type | Status |
|------|------|--------|
| pattern-x | convention | added |
| decision-y | decision | skipped (duplicate) |
```
