# coconut-knowledge

Persistent project knowledge base with ChromaDB vector storage for Claude Code context awareness.

## Overview

This plugin creates and maintains a semantic knowledge graph of your project via MCP, enabling Claude Code to understand project architecture, components, workflows, and design decisions.

### Key Features

- **Deep Project Analysis**: Parallel agents for fast project scanning
- **ChromaDB MCP**: Vector search via `coconut-knowledge-mcp`
- **Git-Based Collections**: Collection name from `{author}_{repo}`
- **Auto-Relationships**: Relationships inferred from content
- **Decision Tracking**: Store and retrieve architectural decisions

## Prerequisites

The plugin uses ChromaDB MCP server with persistent storage. No external setup required.

### MCP Server

Configured in `.mcp.json`:
```json
{
  "mcpServers": {
    "coconut-knowledge-mcp": {
      "command": "uvx",
      "args": [
        "chroma-mcp",
        "--client-type", "persistent",
        "--data-dir", "${CLAUDE_PLUGIN_ROOT}/data/chroma"
      ]
    }
  }
}
```

## Commands

### Initialize Knowledge Graph

```
/coconut-knowledge:init [--force]
```

Deep analysis of project, creates collection from git remote (`author_repo`).

### Search Knowledge

```
/coconut-knowledge:search <query> [--type type] [--k 5]
```

Query the knowledge graph for project context.

### Add Knowledge

```
/coconut-knowledge:add <name> --content '<text>' [--type type] [--tags 'tags']
```

Add knowledge node. Relationships auto-inferred.

### Update Knowledge

```
/coconut-knowledge:update [--full] [--decision 'text']
```

Incremental update based on git changes.

## Collection Naming

**CRITICAL**: Collection = `{author}_{repo}` from git remote.

```bash
git remote get-url origin | sed -E 's|.*[:/]([^/]+)/([^/.]+)(\.git)?$|\1_\2|' | tr '[:upper:]' '[:lower:]' | tr '-' '_'
```

Example: `github.com/franc/my-project` → `franc_my_project`

## Agents

| Agent | Purpose | Model |
|-------|---------|-------|
| project-analyzer | Orchestrates parallel analysis | sonnet |
| architecture-analyzer | System structure, diagrams | haiku |
| component-analyzer | Module deep-dive | haiku |
| integration-analyzer | APIs, databases | haiku |
| convention-analyzer | Patterns, naming | haiku |
| decision-analyzer | ADRs, tech debt | haiku |
| collection-manager | ChromaDB collection setup | haiku |
| knowledge-writer | Batch write to ChromaDB | haiku |
| knowledge-searcher | Query ChromaDB | haiku |
| retrospective-writer | Persist learnings | haiku |

## Node Types

| Type | Description |
|------|-------------|
| architecture | System structure, high-level design |
| component | Modules, services, packages |
| workflow | Processes, data flows |
| integration | External APIs, databases |
| convention | Code patterns, naming |
| decision | Architectural choices |

## MCP Tools Used

- `chroma_list_collections` - List all collections
- `chroma_create_collection` - Create collection
- `chroma_add_documents` - Add/batch add documents
- `chroma_query_documents` - Semantic search
- `chroma_get_documents` - Get by ID
- `chroma_update_documents` - Update documents
- `chroma_get_collection_count` - Document count
- `chroma_delete_collection` - Delete collection

## Data Storage

ChromaDB data stored in: `${CLAUDE_PLUGIN_ROOT}/data/chroma/`

Persistent across sessions, tied to plugin installation.
