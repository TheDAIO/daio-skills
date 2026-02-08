---
description: Generate a ralph-loop ready execution plan from a project description
argument-hint: <project-description>
model: opus
---

You are creating a structured project plan optimized for ralph-loop execution. The project description is: **$ARGUMENTS**

## Your Task

Execute the following phases in order:

---

## Phase 1: Discovery (REQUIRED)

Before creating any plan, you MUST ask clarifying questions to understand the project requirements. Do NOT assume anything.

Use the `AskUserQuestion` tool to ask about:

1. **Tech Stack**: What language, framework, and database should be used? (Provide sensible options based on the project type)

2. **Core Features**: What are the must-have features vs nice-to-have features? Ask for prioritization.

3. **Testing Requirements**: What testing approach? (TDD, unit tests, integration tests, e2e tests, coverage requirements)

4. **Existing Patterns**: Are there existing code patterns, conventions, or files to follow in this project?

5. **Success Criteria**: What does "done" look like? How will we know the project is complete?

Ask follow-up questions as needed until you have clear, actionable requirements. Do NOT proceed to Phase 2 until you have enough information.

---

## Phase 1.5: Chrome MCP Check (For Web Applications)

**If the project is a web application**, you MUST verify that the Chrome MCP is available before proceeding:

1. Check if the `mcp__chrome-*` tools are available (e.g., `mcp__chrome__screenshot`, `mcp__chrome__navigate`)
2. If Chrome MCP is NOT available, STOP and tell the user:
   ```
   ⚠️ This is a web application project, but the Chrome MCP is not available.

   The Chrome MCP is required for visual verification during development.
   Please install and configure the Chrome MCP, then run /plan_project again.

   See: https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-chrome
   ```
3. If Chrome MCP IS available, proceed to Phase 2.

---

## Phase 2: Setup

Once you have clear requirements:

1. **Create thoughts directory**:
   ```bash
   mkdir -p thoughts
   ```

2. **Create PROGRESS.md** for tracking:
   ```markdown
   # Progress Tracker

   ## Current Status
   - **Phase**: Not started
   - **Task**: None
   - **Status**: Ready to begin

   ---

   ## Completed Phases
   _(Mark phases as complete here)_

   ---

   ## Current Phase Notes
   _(Use this section for notes while working on the current phase)_

   ---

   ## Blockers / Issues
   _(Document any blockers or issues encountered)_

   ---

   ## Decisions Made
   _(Record important decisions and their reasoning)_

   ---

   ## Next Actions
   _(What needs to happen next)_
   ```

3. **Add to .gitignore** (if not already present):
   - Check if `.gitignore` exists and contains `thoughts/`
   - If not, add `thoughts/` to `.gitignore`

---

## Phase 3: Plan Generation

Create a structured plan in `thoughts/PLAN.md` with this format:

```markdown
# Project: [Project Name]

---

## Execution Instructions

**Progress Tracking:**
- Use `thoughts/PROGRESS.md` as your scratchpad and progress tracker
- Before starting, read PROGRESS.md to see current status and resume from where you left off
- Update PROGRESS.md as you work: current phase, notes, blockers, decisions made
- Mark checkboxes `[x]` in this file as you complete each task

**Workflow:**
1. Read PROGRESS.md to understand current state
2. Work through phases sequentially
3. For each task: do the work → verify → mark checkbox `[x]` → update PROGRESS.md
4. Complete all verification steps before moving to next phase
5. When all phases complete and verified, output: `<promise>PROJECT COMPLETE</promise>`

**Visual Verification (Web Apps):**
- Use Chrome MCP to take screenshots and verify UI at each phase
- Navigate to pages, interact with elements, and confirm expected behavior

**If interrupted:** Read both files on restart to resume seamlessly.

---

## Overview
[Brief description of what we're building based on discovered requirements]

## Tech Stack
- Language: [chosen language]
- Framework: [chosen framework]
- Database: [if applicable]
- Testing: [testing approach]

---

## Phase 1: [Foundation/Setup]
**Goal**: [What this phase accomplishes]

### Tasks
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

### Tests (REQUIRED — write tests for every feature built in this phase)
- [ ] Write tests for [feature/module built above] — [X]+ tests covering [key scenarios]
- [ ] Write tests for [other feature] — [X]+ tests covering [key scenarios]

### Verification
- [ ] All tests pass: `npm test` (or equivalent)
- [ ] [Specific verification step]
- [ ] [For web apps: Use Chrome MCP to visually verify the UI]

---

## Phase 2: [Core Feature Name]
**Goal**: [What this phase accomplishes]

### Tasks
- [ ] Task 1
- [ ] Task 2

### Tests (REQUIRED — write tests for every feature built in this phase)
- [ ] Write tests for [feature] — [X]+ tests covering [key scenarios]

### Verification
- [ ] All tests pass: `npm test` (or equivalent)
- [ ] [Specific verification step]

---

[Continue with 3-6 total phases]

---

## Completion Criteria

All phases are complete when:
- [ ] All tasks checked off
- [ ] All verification steps pass
- [ ] [Project-specific success criteria from discovery]

When all criteria are met, output: <promise>PROJECT COMPLETE</promise>
```

### Plan Guidelines:
- **3-6 phases** total, each building on the previous
- **Tests in EVERY phase** (this is critical):
  - Every phase that builds features MUST include a `### Tests` section listing specific tests to write
  - Tests should be written alongside implementation, not deferred to a later "testing phase"
  - Specify the number of tests and key scenarios (e.g., "6+ tests covering: valid input, missing fields, duplicate, unauthorized, edge case X")
  - Do NOT create a standalone "write all the tests" phase at the end — that's how you end up with zero tests. Tests belong WITH the code they validate.
  - Verification for each phase should include "All tests pass" as the FIRST check
- Each phase should be **independently verifiable**
- Tasks should be **specific and actionable** (not vague)
- Verification steps should be **automatable** where possible (test commands, curl requests, etc.)
- Earlier phases establish foundation; later phases add features
- Include error handling and edge cases in appropriate phases

### Web Application Visual Verification (If applicable):
For web applications, include Chrome MCP verification steps in each phase:
- After completing UI-related tasks, use Chrome MCP to take screenshots and verify the UI renders correctly
- Include verification steps like: "Use Chrome MCP to navigate to the page and verify [specific element/behavior]"
- Example verification tasks:
  - `Use Chrome MCP to screenshot the homepage and verify the layout`
  - `Use Chrome MCP to test the form submission flow`
  - `Use Chrome MCP to verify the gallery displays songs correctly`

---

## Phase 4: Output

After saving the plan, output to the user:

```
Plan saved to thoughts/PLAN.md

Run with:
/ralph-loop:ralph-loop "Execute the plan in thoughts/PLAN.md" --max-iterations 20 --completion-promise "PROJECT COMPLETE"
```

---

## Important Notes

- **Always ask questions first** - Don't assume requirements
- **Be specific** - Vague plans lead to poor execution
- **Think incrementally** - Each phase should produce working, testable code
- **Tests go WITH the code, not after** - NEVER create a "Phase N: Write Tests" at the end. Every phase that builds a feature must include tests for that feature in the same phase. If Phase 2 builds an auth system, Phase 2 must also include auth tests. A plan where tests are all lumped into a final phase will result in no tests being written.
- **Include verification** - Ralph-loop needs clear signals to know when phases are done
- **Consider the user's existing codebase** - Look at package.json, existing patterns, etc. if relevant
- **Web apps require Chrome MCP** - For visual verification of UI at each phase
