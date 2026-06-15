
# Harsha Claude Workflow
**Author:** Harsha Kothapalli | github.com/HarshaKothapalli7
**Commands & Agents by:** HumanLayer (github.com/humanlayer/humanlayer)

---

## Core Principle
Never exceed 60% context.
Every task is split into 4 phases: Research → Plan → Implement → Validate.
Context is cleared between every phase.
All artifacts are saved to thoughts/shared/ so nothing is ever lost.

---

## Context Budget — Check After Every Turn

| Context % | Action                              |
|-----------|-------------------------------------|
| 0 – 60%   | Work freely                         |
| 60 – 70%  | Run /compact to compress history    |
| 70 – 90%  | Finish current thought, then /clear |
| 90%+      | /clear immediately, no exceptions   |

Run /context after every major turn without fail.

---

## Before Starting Any Task

<important if="starting a task">
1. Run /context — establish your baseline before touching anything
2. Check thoughts/shared/ — search for existing research or plans on this topic
3. Check STATUS.md — know the current state before proceeding
4. Confirm which phase you are in
5. Never combine two phases in one context window
</important>

---

## The 4 Phases

### Phase 1 — Research
Command: /research_codebase
Goal: Understand what exists. NO code is written here.
Output saved to: thoughts/shared/research/YYYY-MM-DD_<task>.md
What it does: Spawns parallel subagents (codebase-analyzer, codebase-locator,
thoughts-locator) to read the codebase and synthesize findings into a research
document with file references and open questions.
After: Run /context. If over 60%, run /clear before Phase 2.

### Phase 2 — Plan
Command: /create_plan
Goal: Turn research findings into a phased implementation plan.
Usage: /create_plan @thoughts/shared/research/YYYY-MM-DD_file.md
Output saved to: thoughts/shared/plans/YYYY-MM-DD_<task>.md
What it does: Reads the research doc, asks clarifying questions, spawns agents
to verify file paths, creates a plan with phases, checkboxes, and success criteria.
After: Run /context. Run /clear before Phase 3.

### Phase 3 — Implement
Command: /implement_plan
Goal: Build exactly one phase of the approved plan. Nothing more.
Usage: /implement_plan @thoughts/shared/plans/YYYY-MM-DD_file.md Phase 1
What it does: Reads the plan, implements only the requested phase, checks off
tasks as completed, runs tests, updates STATUS.md. If reality does not match
the plan it stops and reports before proceeding.
After: Run /context. Run /clear before the next phase or validation.

### Phase 4 — Validate
Command: /validate_plan
Goal: Verify the implementation matches the plan.
Usage: /validate_plan @thoughts/shared/plans/YYYY-MM-DD_file.md Phase 1
What it does: Reads each checked task in the plan, verifies the file exists,
verifies the function was implemented, runs the test, confirms success criteria
is met. Reports PASS / FAIL / PARTIAL per task.
After: If PASS, update STATUS.md. If FAIL, fix before moving to next phase.

---

## Available Subagents

Spawned automatically by phase commands. Can also be invoked directly.

| Agent                     | What it does                                            |
|---------------------------|---------------------------------------------------------|
| codebase-analyzer         | Reads and describes existing code — never modifies      |
| codebase-locator          | Finds files relevant to a task — returns paths only     |
| codebase-pattern-finder   | Identifies patterns and conventions across the codebase |
| thoughts-analyzer         | Reads and summarizes existing thoughts/ documents       |
| thoughts-locator          | Finds existing research and plans in thoughts/          |
| web-search-researcher     | Searches the web and returns links with findings        |

---

## The thoughts/ Directory

thoughts/
  global/           <- globally shared across all repos
  groot/            <- personal notes, never committed
  shared/
    research/       <- Phase 1 output (YYYY-MM-DD_task.md)
    plans/          <- Phase 2 output (YYYY-MM-DD_task.md)
    prs/            <- Phase 4 output and PR descriptions

Symlinked globally. Persists across all projects and sessions.
Never delete research or plan documents.

---

## Code Rules

<important if="writing code">
- Maximum 30 lines per function
- Handle nulls explicitly — never assume clean data
- Write a test for every function created
- No new libraries without explicit approval
- Commit after every completed phase
</important>
