---
description: Search the project knowledge graph for context and information
argument-hint: "<query> [--type architecture|component|workflow|integration|convention|decision] [--k 5]"
---

# Search Project Knowledge Graph

## --help Handler

If `--help` passed, show:

```
/coconut-knowledge:search - Search Knowledge Graph

DESCRIPTION
  Query ChromaDB knowledge graph for project context.

USAGE
  /coconut-knowledge:search <query> [options]

ARGUMENTS
  <query>    Search query (required)

OPTIONS
  --type <type>    Filter by: architecture, component, workflow,
                   integration, convention, decision
  --k <number>     Results to return (default: 5)

EXAMPLES
  /coconut-knowledge:search "authentication"
  /coconut-knowledge:search "API design" --type architecture
  /coconut-knowledge:search "services" --k 10
```

## Execution Steps

### Step 1: Get Collection Name

**Priority**: Check cache first, then fall back to git remote.

1. **Check cache** in `.claude/coconut-metadata.json`:
```bash
cat .claude/coconut-metadata.json 2>/dev/null | grep -o '"collection_name": *"[^"]*"' | cut -d'"' -f4
```

2. **If not cached**, derive from git remote:
```bash
git remote get-url origin 2>/dev/null | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

### Step 2: Parse Arguments

- `query`: Search query (required)
- `--type`: Filter by node type (optional)
- `--k`: Number of results (default: 5)

### Step 3: Execute Search

**Without type filter:**
```
chroma_query_documents(
  collection_name="<collection>",
  query_texts=["<query>"],
  n_results=<k>
)
```

**With type filter:**
```
chroma_query_documents(
  collection_name="<collection>",
  query_texts=["<query>"],
  n_results=<k>,
  where={"type": "<type>"}
)
```

### Step 4: Format Results

```markdown
## Results for: "<query>"

### 1. [Node Name] (type: component, score: 0.85)
**Tags**: tag1, tag2
**Relationships**: depends_on: other-node

Content summary...

### 2. [Next Node]...
```

### Step 5: Show Relationships

For top results, show relationships from metadata:
- Parse `relationships` field
- Display connected nodes

## No Results

If empty results:
1. Check collection exists
2. Suggest broader search terms
3. Try without type filter
