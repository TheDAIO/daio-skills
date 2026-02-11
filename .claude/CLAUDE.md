# DAIO Skills

Shared Claude Code skills for the DAIO community.

## Usage

Clone this repo and add it as a commands source in your Claude Code configuration, or copy individual skill files into your own `~/.claude/commands/` directory.

### Option 1: Symlink the commands folder

```bash
# Clone the repo
git clone https://github.com/TheDAIO/daio-skills.git ~/daio-skills

# Symlink individual commands you want
ln -s ~/daio-skills/.claude/commands/plan_project.md ~/.claude/commands/plan_project.md
```

### Option 2: Copy individual skills

```bash
cp .claude/commands/plan_project.md ~/.claude/commands/
```

## Available Skills

### `/plan_project`
Generates a structured, phase-based execution plan from a project description. Designed to work with ralph-loop for autonomous execution.

**Features:**
- Interactive discovery phase that asks clarifying questions before planning
- Chrome MCP integration for web application visual verification
- Progress tracking via `thoughts/PROGRESS.md`
- Test-driven: every phase includes tests alongside implementation
- 3-6 phase plans with specific, actionable tasks and verification steps

**Usage:**
```
/plan_project Build a REST API for managing a book library
```

### `/link_linear`
Links a Linear team to the current project by parsing a team URL, adding integration details to `CLAUDE.md`, and installing the Linear MCP server.

**Features:**
- Parses Linear team URLs to extract workspace, team, and identifier
- Adds or updates a Linear Integration section in the project's `CLAUDE.md`
- Installs the Linear MCP server for issue management

**Usage:**
```
/link_linear https://linear.app/myworkspace/team/ENG/all
```
