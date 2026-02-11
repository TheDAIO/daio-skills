---
description: Link a Linear team to this project
argument-hint: <linear-team-url>
---

# Link Linear Team

Link a Linear team to this project by adding the team information to CLAUDE.md.

The Linear team URL is: **$ARGUMENTS**

## Instructions

1. **Parse the provided Linear URL** to extract:
   - **Workspace**: The segment after `linear.app/` (e.g., `fioris`)
   - **Issue Identifier**: The segment after `/team/` (e.g., `PLA`)
   - **Team Name**: Ask the user for the team name if not provided

2. **Check if `CLAUDE.md` exists** in the project root:
   - If it doesn't exist, create it
   - If it exists, check if there's already a Linear Integration section

3. **Add or update** the Linear Integration section in `CLAUDE.md` with the following format:

   ```markdown
   ## Linear Integration

   - **Workspace**: <workspace>
   - **Team**: <team_name>
   - **Project URL**: <full_url>
   - **Issue Identifier**: <identifier>
   ```

4. **Install the Linear MCP server** by running:

   ```bash
   claude mcp add --transport http linear-server https://mcp.linear.app/mcp
   ```

5. **Confirm** the changes to the user, including that the Linear MCP has been installed.
