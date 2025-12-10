# coconut-rules

Manage Claude Code rules with **context-based loading** - load only what's relevant per task.

## The Problem

With `@rules/` references, ALL rules load on every interaction:
```markdown
@rules/frontend/react.md      # Loaded even for Python work
@rules/backend/python.md      # Loaded even for React work
@rules/devops/docker.md       # Loaded even for simple edits
```

## The Solution

**Context-based loading**: Critical rules inline, domain rules on-demand.

```markdown
## Critical Rules (Always Loaded)
- Never commit secrets
- Feature branches only

## Rules

| Context | Rule File |
|---------|-----------|
| Python backend | `.claude/rules/python.md` |
| React frontend | `.claude/rules/typescript.md` |
```

Claude reads context files only when working in that domain.

## Structure

```
.claude/
├── CLAUDE.md                    # Critical rules + context table
└── rules/                       # Domain-specific (on-demand)
    ├── python.md
    ├── typescript.md
    ├── docker.md
    └── taskmaster/              # Taskmaster integration rules
        ├── prd-parsing.md
        └── task-expansion.md
```

### Project Rules (in this repo)

```
.claude/rules/
├── plugin-development/          # Plugin development standards
├── marketplace/                 # Marketplace organization
├── general/                     # General coding standards
└── taskmaster/                  # Taskmaster integration rules
```

## Commands

| Command | Purpose |
|---------|---------|
| `/coconut-rules:add-rule [desc]` | Add rule with auto-placement |
| `/coconut-rules:list-rules` | Show structure and status |
| `/coconut-rules:organize` | Organize rules into coconut structure |
| `/coconut-rules:retrospective [--depth] [--dry-run]` | Analyze session for learnings, update rules & KG |

## Quick Start

### Adding a Rule

```
/coconut-rules:add-rule Always use Pydantic models for API validation
```

Claude automatically places it:
- **Critical** (security/universal) → CLAUDE.md inline
- **Context** (domain-specific) → `.claude/rules/python.md`

### Organizing Rules

```
/coconut-rules:organize
```

Structures rules into `.claude/rules/` for context-based loading.

### Checking Status

```
/coconut-rules:list-rules
```

Shows current structure and any issues.

## What Goes Where?

### Critical Rules (CLAUDE.md)
- Security: secrets, auth bypass, input sanitization
- Git: branching, commits
- Universal conventions (80%+ of tasks)
- Keep under 20 lines

### Context Files (.claude/rules/)
- Language patterns: Python, TypeScript, Go
- Framework conventions: React, FastAPI, Next.js
- Tool configs: Docker, Terraform
- Include examples, can be longer

## Example CLAUDE.md

```markdown
# My Project

## Critical Rules

### Security
- Never commit secrets, API keys, or credentials
- Sanitize all user input before database operations

### Git
- Feature branches only, never commit to main
- Run tests before committing

## Rules

Context rules are loaded on-demand from `.claude/rules/`:

| Context | Rule File |
|---------|-----------|
| Python/FastAPI backend | `.claude/rules/python.md` |
| React/TypeScript frontend | `.claude/rules/typescript.md` |
| Docker/containers | `.claude/rules/docker.md` |
```

## Taskmaster Integration

When taskmaster is available, these rules enhance task management:

### PRD Parsing Rules (`.claude/rules/taskmaster/prd-parsing.md`)

After parsing a PRD:
1. Check tasklist with `get-tasks`
2. Add tags to each task based on domain:
   - `frontend`, `backend`, `infra`, `testing`, `docs`, `security`, `data`, `integration`
3. Limit to 1-2 tags per task for clarity

### Task Expansion Rules (`.claude/rules/taskmaster/task-expansion.md`)

When expanding tasks:
1. **Inherit parent tags** to subtasks
2. **Add specific tags** for refined categorization
3. **Run parallel expansions** for independent tasks

```
# Parallel expansion (fast)
[expand-task --id 1] & [expand-task --id 2] & [expand-task --id 3]
```

### Parallelization Benefits

| Approach | 5 Tasks × 2min |
|----------|----------------|
| Sequential | 10 min |
| Parallel (3 batches) | 6 min |
| **Time saved** | **40%** |

## Benefits

- **Faster loading**: Only load rules relevant to current task
- **Better organization**: Clear separation of critical vs domain rules
- **Easier maintenance**: One file per domain, easy to update
- **Scalability**: Add domains without bloating every interaction
- **Taskmaster efficiency**: Parallel task expansion with tag-based grouping

## Retrospective Analysis

Extract learnings from development sessions and automatically update rules and knowledge graph.

### Running a Retrospective

```bash
# Full analysis (default: ultrathink depth)
/coconut-rules:retrospective

# Quick analysis for short sessions
/coconut-rules:retrospective --depth quick

# Preview changes without applying
/coconut-rules:retrospective --dry-run
```

### Analysis Categories

| Code | Category | Focus |
|------|----------|-------|
| M | Mistakes | Root cause analysis |
| G | Good Decisions | Why it worked |
| P | Patterns | Recurring elements |
| D | Debugging | Investigation techniques |
| A | Architecture | Design decisions |

### What Gets Updated

1. **Rules** - New rules added to CLAUDE.md or `.claude/rules/`
2. **Knowledge Graph** - Decisions, patterns, conventions via `coconut-knowledge-graph`
3. **History** - Saved to `.claude/retrospectives/YYYY-MM-DD.md`

### Workflow

```
Session → Retrospective → Parallel Analysis → Batch Review → Apply Changes
                              ↓
                    [session-analyzer]
                    [rule-reviewer]
                    [knowledge-updater]
```

## Skills

| Skill | Purpose |
|-------|---------|
| `retrospective-process` | Session analysis and learning extraction |
| `concise-rule-writing` | Writing precise, short rules (<50 words) |
| `rules-management` | CLAUDE.md organization and structure |

## Agents

| Agent | Purpose |
|-------|---------|
| `rules-organizer` | Organize and structure rules |
| `session-analyzer` | Extract learnings from sessions |
| `rule-reviewer` | Review and propose rule updates |
| `knowledge-updater` | Propose knowledge graph entries |

## Knowledge Graph Integration

Retrospective integrates with `coconut-knowledge-graph` plugin:

```bash
# Session decisions become KG entries
/coconut-knowledge-graph:add "decision-name" --type decision --content "[rationale]"

# Patterns are preserved
/coconut-knowledge-graph:add "pattern-name" --type pattern --content "[description]"
```

Retrospectives are also synced to KG for cross-session learning.
