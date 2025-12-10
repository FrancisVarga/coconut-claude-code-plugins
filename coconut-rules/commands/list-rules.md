---
description: List current rules structure and CLAUDE.md references
---

# List Rules Command

## --help Handler

If the user passes `--help` as an argument, display this help and stop:

```
/coconut-rules:list-rules - List Rules Structure

DESCRIPTION
  Display the current rules organization showing context files
  in .claude/rules/.

USAGE
  /coconut-rules:list-rules
  /coconut-rules:list-rules --help

OUTPUT
  Shows:
  - Critical rules in CLAUDE.md
  - Context files in .claude/rules/
  - Orphaned or missing files
  - Recommendations for optimization

EXAMPLES
  # List all rules
  /coconut-rules:list-rules

SAMPLE OUTPUT

  ## Rules Structure

  ### Critical Rules (Always Loaded)
  From CLAUDE.md:
  - Never commit secrets ✓
  - Feature branches only ✓

  ### Context Files (On-Demand)
  .claude/rules/
  ├── python.md (Python/FastAPI)
  ├── typescript.md (React/TypeScript)
  └── docker.md (Containers)

  ## Summary
  - Critical rules: 2 (in CLAUDE.md)
  - Context files: 3 (loaded on-demand)

INDICATORS
  ✓  Properly configured
  ✗  Issue found
  ⚠️  Recommendation available
```

Display the current rules organization.

## Workflow

1. **Scan directories** for all context files in `.claude/rules/`
2. **Read CLAUDE.md** for references and critical rules
3. **Display structured view** with recommendations

## Instructions

### Step 1: Check Rules Structure

```bash
# Check for coconut rules structure
ls -la .claude/rules/ 2>/dev/null && echo "Rules structure found"
```

### Step 2: Read CLAUDE.md

Look for:
- `## Critical Rules` section
- `## Rules` or `## Context` table referencing `.claude/rules/`

### Step 3: Display Rules Structure

```
## Rules Structure

### Critical Rules (Always Loaded)
From CLAUDE.md:
- Never commit secrets ✓
- Feature branches only ✓
- Run tests before commit ✓

### Context Files (On-Demand)
.claude/rules/
├── python.md (Python/FastAPI)
├── typescript.md (React/TypeScript)
└── docker.md (Containers)

### Context Table
| Working On | Read | Status |
|------------|------|--------|
| Python/FastAPI | python.md | ✓ exists |
| TypeScript/React | typescript.md | ✓ exists |
| Docker | docker.md | ✓ exists |

## Summary
- Critical rules: 3 (in CLAUDE.md)
- Context files: 3 (loaded on-demand)
- Loading optimization: Active
```

### Step 4: Show Recommendations

Based on findings:

- Missing context files referenced in table
- Empty context files
- Context files not in table

## Output Indicators

| Symbol | Meaning |
|--------|---------|
| ✓ | Properly configured |
| ✗ | Issue found |
| ⚠️ | Recommendation |

## Tips

- Run periodically to verify organization
- Check that context table matches actual files
