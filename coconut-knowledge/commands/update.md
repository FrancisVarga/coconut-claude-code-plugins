---
description: Update knowledge graph based on git changes since last sync
argument-hint: "[--full] [--decision 'text']"
---

# Update Project Knowledge Graph

## --help Handler

If `--help` passed, show:

```
/coconut-knowledge:update - Update Knowledge Graph

DESCRIPTION
  Incrementally update based on git changes.
  Relationships auto-inferred.

USAGE
  /coconut-knowledge:update [options]

OPTIONS
  --full              Full re-analysis
  --decision '<text>' Add decision node

EXAMPLES
  /coconut-knowledge:update
  /coconut-knowledge:update --full
  /coconut-knowledge:update --decision "Switched to Redis for caching"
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

### Step 2: Check Collection Status

```
chroma_get_collection_count(collection_name="<collection>")
```

If count=0 or `--full`: run full init instead.

### Step 3: Handle --decision

If `--decision` provided, add decision node:

```
chroma_add_documents(
  collection_name="<collection>",
  documents=["<decision text>"],
  ids=["decision-<slug>"],
  metadatas=[{
    "name": "Decision: <title>",
    "type": "decision",
    "tags": "decision",
    "relationships": ""
  }]
)
```

### Step 4: Analyze Changes (Incremental)

1. Get changed files:
```bash
git diff --name-only HEAD~5 HEAD
```

2. Categorize changes:
   - Architecture: config, structure changes
   - Component: module changes
   - Integration: API, database changes
   - Convention: pattern changes

3. For each category with changes, update nodes via:
```
chroma_update_documents(
  collection_name="<collection>",
  ids=["<node-id>"],
  documents=["<updated content>"]
)
```

Or add new:
```
chroma_add_documents(...)
```

### Step 5: Auto-Update Relationships

For updated nodes, re-infer relationships from content.

### Step 6: Report

```markdown
## Knowledge Graph Updated

**Collection**: author_repo
- Nodes updated: X
- Nodes added: X
- Relationships updated: X
```
