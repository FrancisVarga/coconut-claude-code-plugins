# coconut-commit-work

Intelligent git commits with semantic grouping, conventional commit messages, emoji prefixes, user stories, and **parallel analysis with sequential execution**.

## Features

- **Semantic Grouping**: Analyzes changes and groups them into smallest logical commits
- **Conventional Commits**: Follows conventional commit format with emoji prefixes
- **User Stories**: Each commit includes a scrum-like user story section
- **Commit Template**: Creates/follows `.github/COMMIT_TEMPLATE`
- **Parallel Analysis**: Uses sub-agents to analyze and generate commit messages concurrently
- **Sequential Execution**: Commits execute one at a time to avoid git staging race conditions
- **Fully Automated**: No manual intervention required

## Installation

Add to your Claude Code plugins or copy to `.claude-plugin/`.

## Usage

```bash
# Commit all changes with intelligent grouping and auto-push
/coconut-commit-work:commit-work

# Preview commits without executing (dry run)
/coconut-commit-work:commit-work --dry-run

# Commit without pushing to remote
/coconut-commit-work:commit-work --no-push
```

## Commit Message Format

```
✨ feat(auth): add password reset functionality

## Why (User Story)
As a user who forgot my password, I want to reset it via email so that I can regain access to my account.

## What Changed
- Added `resetPassword` function in src/auth/reset.ts
- Created email template in templates/reset-email.html
- Added reset endpoint in src/api/auth.ts

## Acceptance Criteria
- [ ] User receives reset email within 1 minute
- [ ] Reset link expires after 24 hours
- [ ] Password must meet complexity requirements

## Notes
Uses SendGrid for email delivery.
```

## Emoji Mapping

| Type | Emoji | Description |
|------|-------|-------------|
| feat | ✨ | New feature |
| fix | 🐛 | Bug fix |
| docs | 📝 | Documentation |
| style | 💄 | Formatting |
| refactor | ♻️ | Code restructure |
| test | ✅ | Tests |
| chore | 🔧 | Maintenance |
| perf | ⚡ | Performance |
| ci | 👷 | CI/CD |
| build | 📦 | Build system |

## Grouping Strategy

Changes are grouped by:

1. **Feature Cohesion** - Related functionality together
2. **Layer Separation** - Frontend/backend/config separate
3. **Test Pairing** - Implementation + tests together
4. **Config Isolation** - Config changes standalone
5. **Documentation** - Docs usually separate

## Components

- **Command**: `/commit-work` - Main workflow entry point
- **Agent**: `commit-analyzer` - Semantic analysis and grouping engine
- **Agent**: `commit-executor` - Executes individual commits sequentially

## Execution Model: Parallel Analysis → Sequential Commits

```
┌─────────────────────────────────────────────────────────┐
│                    commit-work                           │
│                                                          │
│  PHASE 1: PARALLEL ANALYSIS (Fast)                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐          │
│  │ analyzer 1 │ │ analyzer 2 │ │ analyzer 3 │          │
│  │ (files 1-5)│ │ (files 6-10│ │ (files 11+)│          │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘          │
│        │              │              │                  │
│        └──────────────┼──────────────┘                  │
│                       ▼                                  │
│              [Commit messages ready]                    │
│                                                          │
│  PHASE 2: SEQUENTIAL EXECUTION (Safe)                   │
│        ┌────────────┐                                   │
│        │ executor 1 │ → commit 1 ✓                      │
│        └─────┬──────┘                                   │
│              ▼                                          │
│        ┌────────────┐                                   │
│        │ executor 2 │ → commit 2 ✓                      │
│        └─────┬──────┘                                   │
│              ▼                                          │
│        ┌────────────┐                                   │
│        │ executor 3 │ → commit 3 ✓                      │
│        └─────┬──────┘                                   │
│              ▼                                          │
│          git push                                       │
└─────────────────────────────────────────────────────────┘
```

### Why This Approach?

**The Problem with Parallel Commits:**
Git's staging area (`.git/index`) is a shared resource. When multiple agents run `git add` and `git commit` in parallel, they create race conditions where one commit may accidentally include files intended for another.

**The Solution:**
- **Parallel Analysis**: Multiple `commit-analyzer` agents can safely analyze files and generate commit messages concurrently (no git state modification)
- **Sequential Execution**: `commit-executor` agents run one at a time, ensuring each commit only includes its intended files

### Performance

| Phase | Execution | Why |
|-------|-----------|-----|
| Analysis | Parallel | Reading files doesn't modify git state |
| Message Generation | Parallel | Pure computation, no git interaction |
| Staging (`git add`) | Sequential | Modifies shared `.git/index` |
| Committing | Sequential | Reads from shared staging area |

## Commit Template

On first run, creates `.github/COMMIT_TEMPLATE` if missing:

```
# [emoji] [type](scope): Subject (max 50 chars)

## Why (User Story)
As a [role], I want [goal] so that [benefit].

## What Changed
-

## Acceptance Criteria
- [ ]

## Notes
```

## License

MIT
