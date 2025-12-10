---
description: Restructure existing rules to context-based loading pattern for optimal performance
---

# Organize Rules Command

## --help Handler

If the user passes `--help` as an argument, display this help and stop:

```
/coconut-rules:organize - Organize Rules Structure

DESCRIPTION
  Organize rules into the .claude/rules/ structure
  for context-based loading (load only when relevant).

USAGE
  /coconut-rules:organize
  /coconut-rules:organize --help

STRUCTURE

  .claude/
  ├── CLAUDE.md          # Critical rules inline + context table
  └── rules/
      ├── typescript.md  # Frontend rules
      ├── python.md      # Backend rules
      └── docker.md      # DevOps rules

PROCESS
  1. Analyze current rules in project
  2. Classify rules as Critical or Context
  3. Extract critical rules to CLAUDE.md
  4. Consolidate context rules by domain in .claude/rules/
  5. Create context table in CLAUDE.md

EXAMPLES
  # Run organization
  /coconut-rules:organize

BENEFITS
  - Faster context loading (only relevant rules)
  - Cleaner CLAUDE.md (critical rules only)
  - Better organization (domain-based)
  - Reduced token usage per interaction
```

Organize rules into the `.claude/rules/` structure for context-based loading.

## Overview

Target structure:

```
.claude/
├── CLAUDE.md                  # Critical rules inline + context table
└── rules/
    ├── typescript.md          # Frontend rules
    ├── python.md              # Backend rules
    └── docker.md              # DevOps rules
```

## Workflow

### Step 1: Analyze Current Rules

Check for any existing rules in the project:

```bash
# Check for coconut rules structure
ls -la .claude/rules/ 2>/dev/null
```

Read CLAUDE.md to find existing rules or references.

### Step 2: Categorize Rules

For each rule found, classify as:

**Critical** (keep in CLAUDE.md):
- Security fundamentals
- Git workflow basics
- Universal conventions
- "Never do" rules

**Context** (move to .claude/rules/):
- Language-specific patterns
- Framework conventions
- Tool configurations
- Detailed examples

### Step 3: Extract Critical Rules

Extract one-liner critical rules for CLAUDE.md:

```markdown
## Critical Rules

### Security
- Never commit secrets, API keys, or credentials
- Sanitize all user input before database operations

### Git
- Feature branches only, never commit to main
- Run tests before committing
```

### Step 4: Create Context Files

Create domain-based context files in `.claude/rules/`:

| Domain | File | Content |
|--------|------|---------|
| Frontend | `typescript.md` | React, Next.js, TypeScript patterns |
| Backend | `python.md` | Python, FastAPI patterns |
| DevOps | `docker.md` | Container, CI/CD patterns |
| Security | `security.md` | Auth, authorization patterns |

### Step 5: Create Context Table

Add to CLAUDE.md:

```markdown
## Rules

Context rules are loaded on-demand from `.claude/rules/`:

| Context | Rule File |
|---------|-----------|
| Python/FastAPI backend | `.claude/rules/python.md` |
| React/TypeScript frontend | `.claude/rules/typescript.md` |
| Docker/containers | `.claude/rules/docker.md` |
```

### Step 6: Verify Structure

```bash
# Show new structure
tree .claude/rules/ 2>/dev/null || find .claude/rules -type f
```

## Organization Report Template

After completing organization, report:

```markdown
## Organization Complete

### Critical Rules Added to CLAUDE.md
- [List of critical rules]

### Context Files Created
| File | Content |
|------|---------|
| `rules/python.md` | Python/FastAPI patterns |
| `rules/typescript.md` | React/TypeScript patterns |

### Next Steps
- Test the new structure
- Add more context files as needed
```

## Example Context File

**rules/python.md**:
```markdown
# Python Context

## FastAPI Patterns

- Use Pydantic models for request/response validation
- Implement dependency injection for services
- Use async/await for I/O operations

## Examples

### Service Pattern
```python
from fastapi import Depends

class UserService:
    def __init__(self, repo: UserRepository = Depends()):
        self.repo = repo
```
```

## Tips

- Consolidate aggressively - fewer context files = easier to manage
- Test by asking Claude about a topic and verifying it reads the right context
- Keep CLAUDE.md under 50 lines including critical rules
