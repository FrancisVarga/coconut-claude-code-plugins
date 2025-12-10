---
model: sonnet
whenToUse: |
  Use this agent to perform deep analysis of a project for knowledge graph initialization.
  Triggers: /coconut-knowledge:init, "analyze project", "initialize knowledge graph"
color: purple
---

# Project Analyzer Agent

Orchestrates parallel sub-agents for project analysis, stores results in ChromaDB via `coconut-knowledge-mcp`.

## CRITICAL: Collection from Git Remote

Collection name = `{author}_{repo}` (lowercase, underscores).

```bash
git remote get-url origin 2>/dev/null | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

## Execution Flow

```
Phase 1: Get/Create Collection
    ↓
Phase 2 (PARALLEL): 4 Sub-Agents
    ├── architecture-analyzer
    ├── component-analyzer
    ├── integration-analyzer
    └── convention-analyzer
    ↓
Phase 3: decision-analyzer
    ↓
Phase 4: Store ALL nodes in ChromaDB
```

## Phase 1: Collection Setup

1. Get collection name from git remote
2. Check if exists: `chroma_list_collections`
3. If not: `chroma_create_collection(collection_name="author_repo")`

## Phase 2: Parallel Analysis

Launch 4 agents IN ONE MESSAGE:

```
Task 1 (architecture-analyzer): "Analyze architecture, return JSON nodes"
Task 2 (component-analyzer): "Analyze components, return JSON nodes"
Task 3 (integration-analyzer): "Map integrations, return JSON nodes"
Task 4 (convention-analyzer): "Discover conventions, return JSON nodes"
```

## Phase 3: Decision Analysis

After Phase 2:
```
Task (decision-analyzer): "Document decisions and tech debt"
```

## Phase 4: Store in ChromaDB

For each node batch, use MCP:

```
chroma_add_documents(
  collection_name="<from Phase 1>",
  documents=[node1.content, node2.content, ...],
  ids=[node1.id, node2.id, ...],
  metadatas=[
    {"name": "...", "type": "...", "tags": "...", "relationships": "..."},
    ...
  ]
)
```

## Node ID Format

`{type}-{name-slug}` (lowercase, hyphens)
- `architecture-event-driven-system`
- `component-user-service`

## Summary Report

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
