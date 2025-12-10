# coconut-workflow

Interactive workflow creation assistant that helps teams create Claude Code slash commands through conversational requirements gathering.

## Features

- **Conversational Creation**: Natural dialogue to understand workflow requirements
- **Smart Routing**: Automatically determines if request needs a simple workflow (slash command) or full plugin
- **Auto-Validation**: Validates created workflows against best practices
- **Team Standards**: Ensures consistent workflow quality across the team

## Usage

```bash
# Start interactive workflow creation
/coconut-workflow:create

# Start with initial description
/coconut-workflow:create "git commit workflow with conventional commits"
```

## How It Works

1. **Requirements Gathering**: Claude asks questions to understand what you need
2. **Scope Decision**: Determines if this is a workflow (slash command) or needs a full plugin
3. **Creation**: Generates the workflow file in `.claude/commands/`
4. **Validation**: Automatically validates the created workflow
5. **Explanation**: Explains how to use the new workflow

## Components

- **Command**: `/coconut-workflow:create` - Main entry point
- **Skill**: `workflow-creation` - Decision criteria and best practices
- **Agent**: `workflow-validator` - Validates created workflows

## Workflow vs Plugin Decision

| Choose **Workflow** when: | Choose **Plugin** when: |
|---------------------------|------------------------|
| Single-purpose task | Multiple related commands |
| No persistent state | Needs hooks, agents, or skills |
| One-shot execution | External service integration |
| Project-specific | Reusable across projects |

## Installation

This plugin is part of the `my-claude-code-plugins` collection. Ensure the plugin directory is loaded in Claude Code.
