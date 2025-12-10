---
description: Add specific knowledge to the project knowledge graph
argument-hint: "<name> --content '<text>' | --file <path.md> [--type architecture|component|workflow|integration|convention|decision] [--tags 'tag1,tag2']"
---

# Add Knowledge to Graph

## --help Handler

If `--help` passed, show:

```
/coconut-knowledge:add - Add Knowledge Node

DESCRIPTION
  Add knowledge to ChromaDB. Relationships auto-inferred.

USAGE
  /coconut-knowledge:add <name> --content '<text>' [options]
  /coconut-knowledge:add <name> --file <path> [options]

ARGUMENTS
  <name>    Human-readable name for the node

OPTIONS
  --content '<text>'    Direct text content
  --file <path>         Path to .md or .txt file
  --type <type>         Node type (default: concept)
  --tags '<tags>'       Comma-separated tags

EXAMPLES
  /coconut-knowledge:add "Database Selection" \
    --content "Chose PostgreSQL for ACID" --type decision

  /coconut-knowledge:add "API Guidelines" \
    --file docs/api.md --type convention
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

- `name`: Node name (required)
- `--content` OR `--file`: Content source
- `--type`: Node type (default: "concept")
- `--tags`: Comma-separated tags

### Step 3: Generate Node ID

Format: `{type}-{name-slug}`

```bash
echo "<name>" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]/-/g' | sed 's/--*/-/g'
```

### Step 4: Add to ChromaDB

```
chroma_add_documents(
  collection_name="<collection>",
  documents=["<content>"],
  ids=["<type>-<name-slug>"],
  metadatas=[{
    "name": "<name>",
    "type": "<type>",
    "tags": "<tags>",
    "relationships": ""
  }]
)
```

### Step 5: Auto-Infer Relationships

1. Search for related nodes:
```
chroma_query_documents(
  collection_name="<collection>",
  query_texts=["<key terms from content>"],
  n_results=5
)
```

2. Analyze content for patterns:
   - "depends on X" → `depends_on`
   - "uses X" → `uses`
   - "implements X" → `implements`

3. Update node with relationships:
```
chroma_update_documents(
  collection_name="<collection>",
  ids=["<node-id>"],
  metadatas=[{"relationships": "target_id:rel_type,target_id2:rel_type2"}]
)
```

### Step 6: Confirm

Report:
- Node ID created
- Type and tags
- Relationships inferred
