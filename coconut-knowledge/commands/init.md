---
description: Initialize knowledge graph for current project with deep analysis
argument-hint: "[--force]"
---

# Initialize Project Knowledge Graph

## --help Handler

If `--help` passed, show:

```
/coconut-knowledge:init - Initialize Knowledge Graph

DESCRIPTION
  Deep analysis of project, stores in ChromaDB via MCP.
  Collection name from git remote: author_repo

USAGE
  /coconut-knowledge:init [--force]

OPTIONS
  --force    Clear existing collection before init

PROCESS
  1. Get/create collection from git remote
  2. Parallel analysis (architecture, components, integrations, conventions)
  3. Decision analysis
  4. Store all nodes in ChromaDB

PREREQUISITES
  - Git repository with remote configured
  - coconut-knowledge-mcp server running
```

## Execution Steps

### Step 1: Get Collection Name

**Priority**: Check cache first, then derive from git remote.

1. **Check cache** in `.claude/coconut-metadata.json`:
```bash
cat .claude/coconut-metadata.json 2>/dev/null | grep -o '"collection_name": *"[^"]*"' | cut -d'"' -f4
```

2. **If not cached**, derive from git remote:
```bash
git remote get-url origin 2>/dev/null | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

3. **Cache the collection name** in `.claude/coconut-metadata.json`:
   - Read existing file (or create empty JSON if not exists)
   - Add/update `knowledge_graph.collection_name` field
   - Write back to file

Example cache update:
```json
{
  "knowledge_graph": {
    "collection_name": "author_repo",
    "last_init": "2025-12-10T00:00:00Z"
  }
}
```

### Step 2: Ensure Collection Exists

Check and create via MCP:

```
chroma_list_collections
```

If collection not in list:
```
chroma_create_collection(collection_name="<collection>")
```

If `--force`: delete then recreate:
```
chroma_delete_collection(collection_name="<collection>")
chroma_create_collection(collection_name="<collection>")
```

### Step 3: Launch Project Analyzer

Use Task tool with `project-analyzer` agent:

```
Task: "Analyze this project and create knowledge nodes.
Collection: <collection_name>
Store all results in ChromaDB using chroma_add_documents."
```

### Step 4: Report Results

```markdown
# Knowledge Graph Initialized

**Collection**: author_repo
**Nodes**: X total

| Type | Count |
|------|-------|
| architecture | X |
| component | X |
| integration | X |
| convention | X |
| decision | X |
```
