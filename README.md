# Coconut Claude Code Plugins

A collection of Claude Code plugins for intelligent git workflows, rules management, and workflow automation.

## Table of Contents

- [Overview](#overview)
- [Plugins](#plugins)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Plugin Details](#plugin-details)
- [Architecture](#architecture)
- [Flow Diagrams](#flow-diagrams)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Overview

Coconut is a curated collection of Claude Code plugins designed to enhance developer productivity through:

- **Intelligent Git Commits**: Semantic grouping with conventional commits and user stories
- **Rules Management**: Context-based loading for efficient token usage
- **Workflow Automation**: Conversational workflow creation for teams

### Collection Stats

| Metric | Value |
|--------|-------|
| Plugins | 3 |
| Total Commands | 6 |
| Total Agents | 7 |
| Total Skills | 4 |

## Plugins

| Plugin | Version | Description |
|--------|---------|-------------|
| [coconut-commit-work](#coconut-commit-work) | 0.2.0 | Intelligent git commits with semantic grouping and parallel execution |
| [coconut-rules](#coconut-rules) | 3.0.0 | Context-based rules management with retrospective analysis |
| [coconut-workflow](#coconut-workflow) | 0.1.0 | Interactive workflow creation through conversational requirements |

## Installation

### Option 1: Clone and Symlink (Recommended for Development)

```bash
# Clone the repository
git clone https://github.com/FrancisVarga/coconut-claude-code-plugins.git

# Symlink to Claude Code plugins directory
ln -s $(pwd)/coconut-claude-code-plugins ~/.claude/plugins/coconut
```

### Option 2: Copy Individual Plugins

```bash
# Copy specific plugin to global plugins
cp -r coconut-commit-work ~/.claude/plugins/

# Or copy to project-specific plugins
cp -r coconut-rules /path/to/project/.claude-plugin/
```

### Option 3: Use as Marketplace Collection

The `marketplace.json` file defines this as a plugin collection:

```json
{
  "name": "coconut-claude-code-plugins",
  "plugins": [
    { "name": "coconut-commit-work", "source": "./coconut-commit-work" },
    { "name": "coconut-workflow", "source": "./coconut-workflow" },
    { "name": "coconut-rules", "source": "./coconut-rules" }
  ]
}
```

## Quick Start

### Commit Your Changes Intelligently

```bash
# Analyze, group, commit, and push all changes
/coconut-commit-work:commit-work

# Preview without executing
/coconut-commit-work:commit-work --dry-run
```

### Add a New Rule

```bash
# Add rule with automatic placement
/coconut-rules:add-rule Always validate API inputs with Pydantic

# Run retrospective to extract session learnings
/coconut-rules:retrospective
```

### Create a Workflow

```bash
# Start interactive workflow creation
/coconut-workflow:create

# Start with description
/coconut-workflow:create "deploy to staging with approval"
```

## Plugin Details

### coconut-commit-work

**Intelligent git commits with semantic grouping, conventional commit messages, emoji prefixes, user stories, and parallel sub-agent execution.**

#### Commands

| Command | Description |
|---------|-------------|
| `/coconut-commit-work:commit-work` | Analyze and commit changes with semantic grouping |
| `/coconut-commit-work:commit-work --dry-run` | Preview commits without executing |
| `/coconut-commit-work:commit-work --no-push` | Commit without pushing to remote |

#### Agents

| Agent | Purpose | Model |
|-------|---------|-------|
| `commit-analyzer` | Semantic analysis and grouping | Inherited |
| `commit-executor` | Execute single atomic commit | Haiku (fast) |

#### Features

- **Semantic Grouping**: Groups changes by feature, layer, or concern
- **Conventional Commits**: Emoji prefixes with proper format
- **User Stories**: Scrum-like user story in each commit
- **Parallel Analysis**: Fast multi-agent analysis
- **Sequential Execution**: Safe atomic commits

#### Commit Format

```
✨ feat(auth): add password reset functionality

## Why (User Story)
As a user who forgot my password, I want to reset it via email so that I can regain access.

## What Changed
- Added resetPassword function in src/auth/reset.ts
- Created email template in templates/reset-email.html

## Acceptance Criteria
- [ ] User receives reset email within 1 minute
- [ ] Reset link expires after 24 hours
```

[Full Documentation](./coconut-commit-work/README.md)

---

### coconut-rules

**Manage Claude Code rules with context-based loading, retrospective analysis, and knowledge graph integration.**

#### Commands

| Command | Description |
|---------|-------------|
| `/coconut-rules:add-rule [desc]` | Add rule with automatic placement |
| `/coconut-rules:list-rules` | Show current structure and status |
| `/coconut-rules:organize` | Restructure rules for context-based loading |
| `/coconut-rules:retrospective` | Analyze session for learnings |

#### Agents

| Agent | Purpose |
|-------|---------|
| `session-analyzer` | Extract learnings from sessions |
| `rule-reviewer` | Review and propose rule updates |
| `rules-organizer` | Organize and structure rules |
| `knowledge-updater` | Propose knowledge graph entries |

#### Skills

| Skill | Purpose |
|-------|---------|
| `retrospective-process` | Session analysis framework |
| `concise-rule-writing` | Writing precise rules (<50 words) |
| `rules-management` | CLAUDE.md organization |

#### The Problem It Solves

With `@rules/` references, ALL rules load on every interaction:
```markdown
@rules/frontend/react.md      # Loaded even for Python work
@rules/backend/python.md      # Loaded even for React work
```

#### The Solution

Context-based loading: Critical rules inline, domain rules on-demand.

```
.claude/
├── CLAUDE.md                    # Critical rules + context table
└── rules/                       # Domain-specific (on-demand)
    ├── python.md
    ├── typescript.md
    └── docker.md
```

[Full Documentation](./coconut-rules/README.md)

---

### coconut-workflow

**Interactive workflow creation assistant that helps teams create Claude Code slash commands through conversational requirements gathering.**

#### Commands

| Command | Description |
|---------|-------------|
| `/coconut-workflow:create` | Start interactive workflow creation |
| `/coconut-workflow:create [desc]` | Start with initial description |

#### Agents

| Agent | Purpose |
|-------|---------|
| `workflow-validator` | Validates created workflows |

#### Skills

| Skill | Purpose |
|-------|---------|
| `workflow-creation` | Decision criteria and best practices |

#### Workflow vs Plugin Decision

| Choose **Workflow** when: | Choose **Plugin** when: |
|---------------------------|------------------------|
| Single-purpose task | Multiple related commands |
| No persistent state | Needs hooks, agents, or skills |
| One-shot execution | External service integration |
| Project-specific | Reusable across projects |

[Full Documentation](./coconut-workflow/README.md)

---

## Architecture

### Directory Structure

```
coconut-claude-code-plugins/
├── .claude-plugin/
│   └── marketplace.json         # Collection manifest
├── .github/
│   └── COMMIT_TEMPLATE          # Conventional commit template
│
├── coconut-commit-work/         # Git commit plugin
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── agents/
│   │   ├── commit-analyzer.md
│   │   └── commit-executor.md
│   ├── commands/
│   │   └── commit-work.md
│   └── README.md
│
├── coconut-rules/               # Rules management plugin
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── agents/
│   │   ├── rule-reviewer.md
│   │   ├── rules-organizer.md
│   │   ├── session-analyzer.md
│   │   └── knowledge-updater.md
│   ├── commands/
│   │   ├── add-rule.md
│   │   ├── list-rules.md
│   │   ├── organize.md
│   │   └── retrospective.md
│   ├── skills/
│   │   ├── concise-rule-writing/
│   │   ├── retrospective-process/
│   │   └── rules-management/
│   └── README.md
│
├── coconut-workflow/            # Workflow creation plugin
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── agents/
│   │   └── workflow-validator.md
│   ├── commands/
│   │   └── create.md
│   ├── skills/
│   │   └── workflow-creation/
│   └── README.md
│
└── README.md                    # This file
```

### Component Types

| Type | Location | Purpose | Context Load |
|------|----------|---------|--------------|
| **Commands** | `commands/*.md` | User-invoked workflows | On invocation |
| **Agents** | `agents/*.md` | Autonomous sub-tasks | When spawned |
| **Skills** | `skills/*/SKILL.md` | Guidance/conventions | On-demand via Skill tool |
| **Hooks** | `hooks/*.md` | Event-triggered actions | On matching events |

### Execution Models

#### Parallel Analysis → Sequential Execution (coconut-commit-work)

```
┌─────────────────────────────────────────────┐
│  PHASE 1: PARALLEL ANALYSIS (Fast)          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐    │
│  │analyzer 1│ │analyzer 2│ │analyzer 3│    │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘    │
│       └────────────┼────────────┘           │
│                    ▼                        │
│           [Messages ready]                  │
│                                             │
│  PHASE 2: SEQUENTIAL EXECUTION (Safe)       │
│       executor 1 → executor 2 → executor 3  │
│                    ▼                        │
│                git push                     │
└─────────────────────────────────────────────┘
```

#### Parallel Agent Analysis (coconut-rules retrospective)

```
Session → Retrospective
              ↓
    ┌─────────┼─────────┐
    ▼         ▼         ▼
[session-  [rule-    [knowledge-
 analyzer]  reviewer]  updater]
    └─────────┼─────────┘
              ▼
       Batch Review
              ▼
       Apply Changes
```

## Flow Diagrams

Detailed Mermaid diagrams are available in [`docs/architecture.md`](./docs/architecture.md):

| Diagram | Description |
|---------|-------------|
| Collection Overview | All plugins and their components |
| coconut-commit-work Flow | Complete commit workflow from input to push |
| commit-analyzer Agent | Semantic grouping decision tree |
| commit-executor Agent | Single commit execution steps |
| coconut-rules Flow | All 4 commands and their workflows |
| Context-Based Loading | Before/after token efficiency comparison |
| coconut-workflow Flow | Workflow creation with decision points |
| Workflow vs Plugin Decision | When to use which approach |
| Plugin Component Hierarchy | Commands, agents, skills, hooks relationships |
| Execution Model Comparison | Sequential vs parallel vs hybrid |
| Data Flow | Sources, processing, and outputs |

### Quick Preview: Execution Model

```mermaid
flowchart LR
    subgraph Hybrid["coconut-commit-work: Hybrid Execution"]
        H1[Analyze 1] --> H5[Merge]
        H2[Analyze 2] --> H5
        H3[Analyze 3] --> H5
        H5 --> H6[Execute 1]
        H6 --> H7[Execute 2]
        H7 --> H8[Execute 3]
    end
```

**Why hybrid?** Git's staging area is shared, so commits must be sequential. But analysis is read-only, so it can be parallel.

## Development

### Local Development Setup

```bash
# Clone repository
git clone https://github.com/FrancisVarga/coconut-claude-code-plugins.git
cd coconut-claude-code-plugins

# Link for testing
ln -s $(pwd) ~/.claude/plugins/coconut-dev

# Test a command
/coconut-commit-work:commit-work --dry-run
```

### Creating a New Plugin

1. Create plugin directory structure:
   ```bash
   mkdir -p my-plugin/.claude-plugin
   mkdir -p my-plugin/{commands,agents,skills}
   ```

2. Create `plugin.json`:
   ```json
   {
     "name": "coconut-my-plugin",
     "version": "0.1.0",
     "description": "My awesome plugin"
   }
   ```

3. Add to `marketplace.json`:
   ```json
   {
     "plugins": [
       { "name": "coconut-my-plugin", "source": "./my-plugin" }
     ]
   }
   ```

### Testing

```bash
# Test specific command
/coconut-commit-work:commit-work --help

# Dry run to preview
/coconut-commit-work:commit-work --dry-run

# Test workflow creation
/coconut-workflow:create "test workflow"
```

### Best Practices

1. **Commands**: Clear help text, argument hints, step-by-step workflows
2. **Agents**: Focused system prompts, specific examples, appropriate model selection
3. **Skills**: Progressive disclosure, on-demand loading, clear guidance
4. **Documentation**: Comprehensive README in each plugin directory

## Command Reference

### All Available Commands

| Plugin | Command | Description |
|--------|---------|-------------|
| commit-work | `/coconut-commit-work:commit-work` | Intelligent git commits |
| commit-work | `/coconut-commit-work:commit-work --dry-run` | Preview commits |
| commit-work | `/coconut-commit-work:commit-work --no-push` | Commit without push |
| rules | `/coconut-rules:add-rule [desc]` | Add rule |
| rules | `/coconut-rules:list-rules` | List rules |
| rules | `/coconut-rules:organize` | Organize rules |
| rules | `/coconut-rules:retrospective` | Session analysis |
| workflow | `/coconut-workflow:create` | Create workflow |

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Test thoroughly with dry-run modes
5. Commit with conventional commits
6. Submit a pull request

### Contribution Guidelines

- Follow existing plugin structure
- Include comprehensive README for new plugins
- Add to marketplace.json for new plugins
- Test all commands before submitting
- Use conventional commit messages

## Author

**Francis Varga**
- Email: francis@phili-tech.org
- GitHub: [@FrancisVarga](https://github.com/FrancisVarga)

## License

MIT

---

**Coconut**: Making Claude Code workflows smarter, one plugin at a time.
