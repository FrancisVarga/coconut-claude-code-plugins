# coconut-commit-work

Intelligent git commits with semantic grouping, conventional commit messages, emoji prefixes, user stories, and **parallel analysis with sequential execution**.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Commit Message Format](#commit-message-format)
- [Emoji Mapping](#emoji-mapping)
- [Grouping Strategy](#grouping-strategy)
- [Architecture](#architecture)
- [Execution Model](#execution-model)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

| Feature | Description |
|---------|-------------|
| **Semantic Grouping** | Analyzes changes and groups them into smallest logical commits |
| **Conventional Commits** | Follows conventional commit format with emoji prefixes |
| **User Stories** | Each commit includes a scrum-like user story section |
| **Acceptance Criteria** | Auto-generated testable criteria for each commit |
| **Commit Template** | Creates/follows `.github/COMMIT_TEMPLATE` |
| **Parallel Analysis** | Uses sub-agents to analyze and generate commit messages concurrently |
| **Sequential Execution** | Commits execute one at a time to avoid git staging race conditions |
| **Auto-Push** | Automatically pushes to remote after successful commits |
| **Dry Run Mode** | Preview commits without executing |

## Installation

### Option 1: Copy to Project

```bash
# Copy plugin to your project's .claude-plugin directory
cp -r coconut-commit-work /path/to/your/project/.claude-plugin/
```

### Option 2: Add to Claude Code Plugins Directory

```bash
# Copy to global plugins directory
cp -r coconut-commit-work ~/.claude/plugins/
```

### Option 3: Symlink for Development

```bash
# Create symlink for easy updates
ln -s /path/to/coconut-commit-work ~/.claude/plugins/coconut-commit-work
```

## Quick Start

```bash
# 1. Make your code changes
vim src/feature.ts

# 2. Run the intelligent commit workflow
/coconut-commit-work:commit-work

# That's it! Changes are analyzed, grouped, committed, and pushed.
```

## Usage

### Basic Commands

```bash
# Commit all changes with intelligent grouping and auto-push (default)
/coconut-commit-work:commit-work

# Preview commits without executing (dry run)
/coconut-commit-work:commit-work --dry-run

# Commit without pushing to remote
/coconut-commit-work:commit-work --no-push

# Show help
/coconut-commit-work:commit-work --help
```

### Command Options

| Option | Description | Default |
|--------|-------------|---------|
| `--dry-run` | Preview commits without executing | Off |
| `--no-push` | Skip auto-push after commits | Off (push enabled) |
| `--help` | Show help message | - |

### Typical Workflow

1. **Make changes** across multiple files
2. **Run `/coconut-commit-work:commit-work`**
3. **Review** the semantic groupings (or use `--dry-run` first)
4. **Commits are created** with proper messages and user stories
5. **Changes are pushed** to remote automatically

## Commit Message Format

Every commit follows this structured format:

```
[emoji] [type](scope): Subject line (max 50 chars)

## Why (User Story)
As a [specific role], I want [specific goal] so that [measurable benefit].

## What Changed
- Specific change 1 with file reference
- Specific change 2 with context

## Acceptance Criteria
- [ ] Testable criterion 1
- [ ] Testable criterion 2

## Notes
Technical context, dependencies, or implementation details.
```

### Example Commit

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
Uses SendGrid for email delivery. Rate limited to 3 attempts per hour.
```

## Emoji Mapping

| Type | Emoji | When to Use |
|------|-------|-------------|
| `feat` | ✨ | New feature or capability |
| `fix` | 🐛 | Bug fix |
| `docs` | 📝 | Documentation only |
| `style` | 💄 | Formatting, whitespace (no logic change) |
| `refactor` | ♻️ | Code restructure without behavior change |
| `test` | ✅ | Adding or updating tests |
| `chore` | 🔧 | Maintenance, deps, tooling |
| `perf` | ⚡ | Performance improvement |
| `ci` | 👷 | CI/CD configuration |
| `build` | 📦 | Build system, packaging |

## Grouping Strategy

Changes are analyzed and grouped using these strategies (in priority order):

### 1. Feature Cohesion
Related functionality goes together:
- Implementation + its types/interfaces
- Component + its styles + its tests
- API endpoint + its handler + its validation

### 2. Layer Separation
Architectural layers stay separate:
- Frontend changes separate from backend
- Database migrations separate from application code
- Infrastructure/config separate from business logic

### 3. Test Pairing
Tests with their implementations:
- New feature + its unit tests = one commit
- Bug fix + its regression test = one commit

### 4. Config Isolation
Configuration changes standalone:
- `package.json` changes alone
- Environment config alone
- Build configuration alone

### 5. Documentation
Docs usually separate:
- README updates standalone
- API docs can go with API changes
- Comments-only changes standalone

## Architecture

### Components

```
coconut-commit-work/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── commands/
│   └── commit-work.md       # Main workflow entry point
├── agents/
│   ├── commit-analyzer.md   # Semantic analysis and grouping engine
│   └── commit-executor.md   # Individual commit execution
└── README.md                # This file
```

### Component Descriptions

| Component | Purpose | Model |
|-----------|---------|-------|
| `commit-work` | Main workflow orchestrator | Parent context |
| `commit-analyzer` | Semantic analysis, file grouping, message generation | Inherited |
| `commit-executor` | Execute single atomic commit | Haiku (fast) |

## Execution Model

### Parallel Analysis → Sequential Commits

```
┌─────────────────────────────────────────────────────────┐
│                    commit-work                          │
│                                                         │
│  PHASE 1: PARALLEL ANALYSIS (Fast)                     │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐         │
│  │ analyzer 1 │ │ analyzer 2 │ │ analyzer 3 │         │
│  │ (files 1-5)│ │ (files 6-10│ │ (files 11+)│         │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘         │
│        │              │              │                 │
│        └──────────────┼──────────────┘                 │
│                       ▼                                │
│              [Commit messages ready]                   │
│                                                         │
│  PHASE 2: SEQUENTIAL EXECUTION (Safe)                  │
│        ┌────────────┐                                  │
│        │ executor 1 │ → commit 1 ✓                     │
│        └─────┬──────┘                                  │
│              ▼                                         │
│        ┌────────────┐                                  │
│        │ executor 2 │ → commit 2 ✓                     │
│        └─────┬──────┘                                  │
│              ▼                                         │
│        ┌────────────┐                                  │
│        │ executor 3 │ → commit 3 ✓                     │
│        └─────┬──────┘                                  │
│              ▼                                         │
│          git push                                      │
└─────────────────────────────────────────────────────────┘
```

### Why This Approach?

**The Problem with Parallel Commits:**
Git's staging area (`.git/index`) is a shared resource. When multiple agents run `git add` and `git commit` in parallel, they create race conditions where one commit may accidentally include files intended for another.

**The Solution:**
- **Parallel Analysis**: Multiple `commit-analyzer` agents can safely analyze files and generate commit messages concurrently (no git state modification)
- **Sequential Execution**: `commit-executor` agents run one at a time, ensuring each commit only includes its intended files

### Performance Characteristics

| Phase | Execution | Why |
|-------|-----------|-----|
| Analysis | Parallel | Reading files doesn't modify git state |
| Message Generation | Parallel | Pure computation, no git interaction |
| Staging (`git add`) | Sequential | Modifies shared `.git/index` |
| Committing | Sequential | Reads from shared staging area |

### Execution Order

Commits are executed in dependency order for clean `git bisect`:
1. Infrastructure/config changes first
2. Database migrations
3. Backend/API changes
4. Frontend changes
5. Tests
6. Documentation last

## Configuration

### Commit Template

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

# ---
# Author: [GIT_USER_NAME] <[GIT_USER_EMAIL]>
#
# Emoji Reference:
# ✨ feat     = New feature
# 🐛 fix      = Bug fix
# 📝 docs     = Documentation
# 💄 style    = Formatting (no code change)
# ♻️ refactor = Code restructure
# ✅ test     = Tests
# 🔧 chore    = Maintenance
# ⚡ perf     = Performance
# 👷 ci       = CI/CD
# 📦 build    = Build system
```

### Git Configuration

The plugin uses your existing git configuration:
- `git config user.name` - For commit authorship
- `git config user.email` - For commit authorship
- `git remote` - For push operations

## Troubleshooting

### Common Issues

#### "No changes to commit"
```
Problem: Git status shows no changes
Solution: Ensure you have unstaged or staged changes before running
Check: git status
```

#### "Push failed - no upstream"
```
Problem: Branch doesn't have an upstream tracking branch
Solution: Plugin will automatically run `git push -u origin <branch>`
Manual: git push -u origin $(git branch --show-current)
```

#### "Pre-commit hook modified files"
```
Problem: Pre-commit hooks (linting, formatting) modified staged files
Solution: Plugin will detect and report modifications
Action: Review modifications and re-run if needed
```

#### "Staging race condition detected"
```
Problem: Parallel execution attempted (should not happen)
Solution: Plugin enforces sequential execution for staging
Check: Ensure you're using the latest plugin version
```

### Debug Mode

For debugging, use dry-run to preview without executing:

```bash
/coconut-commit-work:commit-work --dry-run
```

This shows:
- Proposed commit groups
- Files in each group
- Generated commit messages
- Execution order

### Manual Recovery

If commits are partially created:

```bash
# View recent commits
git log --oneline -10

# Reset to before commits (keep changes)
git reset --soft HEAD~N  # N = number of commits to undo

# Or reset to specific commit
git reset --soft <commit-hash>
```

## Best Practices

### When to Use This Plugin

| Scenario | Recommendation |
|----------|----------------|
| Multiple related changes | Use `commit-work` |
| Single file change | Manual commit may be faster |
| Large refactoring | Use with `--dry-run` first |
| Merge conflicts | Resolve first, then use `commit-work` |

### Commit Quality Tips

1. **Make atomic changes** - Each logical change should be complete
2. **Review dry-run output** - Use `--dry-run` for large changesets
3. **Check groupings** - Verify semantic groupings make sense
4. **Test before commit** - Ensure code works before committing

## Advanced Usage

### Integration with CI/CD

The structured commit format enables:
- Automated changelog generation
- Semantic versioning automation
- User story tracking
- Acceptance criteria validation

### Customizing Behavior

To customize commit message format or grouping strategy, modify:
- `agents/commit-analyzer.md` - Grouping logic
- `commands/commit-work.md` - Workflow steps

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests (if available)
5. Submit a pull request

### Development Setup

```bash
# Clone repository
git clone <repo-url>
cd coconut-commit-work

# Link for testing
ln -s $(pwd) ~/.claude/plugins/coconut-commit-work-dev

# Make changes and test
/coconut-commit-work-dev:commit-work --dry-run
```

## Version History

| Version | Changes |
|---------|---------|
| 0.2.0 | Added parallel analysis, sequential execution, auto-push |
| 0.1.0 | Initial release with semantic grouping |

## License

MIT

---

**Made with semantic understanding for cleaner git history.**
