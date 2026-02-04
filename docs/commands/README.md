# Cursor User Commands

This folder contains shared Cursor IDE user commands for the team. These commands help standardize our AI-assisted development workflow.

## Setup

To use these commands, copy them to your local Cursor commands folder:

```bash
# macOS/Linux
cp docs/commands/*.md ~/.cursor/commands/

# Or create symlinks to stay in sync
ln -sf "$(pwd)/docs/commands/"*.md ~/.cursor/commands/
```

## Available Commands

| Command | Description |
|---------|-------------|
| `/new-feature` | Start a new feature or bug fix connected to a GitHub issue |
| `/prototype-ui` | Explore UI/UX approaches before committing to implementation |
| `/cleanup-ai-slop` | Review and remove AI-generated code patterns that don't match our codebase style |
| `/commit` | Create well-structured git commits with conventional commit format |
| `/test` | Run all checks (lint, types, tests) and fix failures iteratively |
| `/review-pr` | Run automated checks and code review before asking for human review |
| `/create-pr` | Create a pull request with proper description, labels, and reviewers |
| `/ship-feature` | Post-merge cleanup: close issues, changelog, docs ⚠️ *WIP* |

## Workflow

**Starting a feature:**
1. `/new-feature` - Create branch from GitHub issue, clarify requirements, validate understanding
2. `/prototype-ui` - *(optional)* Explore UI approaches before building

**During development:**
- `/test` - Run tests after making changes, fix failures iteratively

**When finishing a feature:**
1. `/cleanup-ai-slop` - Clean up any AI artifacts
2. `/commit` - Create atomic, well-described commits
3. `/review-pr` - Run in a **new chat session** to validate before human review
4. `/create-pr` - Open a PR with proper metadata

**After merge:**
- `/ship-feature` - Close issues, update changelog, trigger docs ⚠️ *WIP*

## Contributing

When updating these commands:
1. Edit the files in this folder
2. Test the changes locally
3. Commit with `docs(commands): <description>`
