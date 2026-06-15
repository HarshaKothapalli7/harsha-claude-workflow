
# harsha-claude-workflow


> Built by [Harsha Kothapalli](https://github.com/HarshaKothapalli7)

---

## Core Principle

> "Never exceed 60% context. Split work into 4 phases:
> Research → Plan → Implement → Validate.
> Clear context between each."
> — Ashley Ha

---

## One-Time Machine Setup

npm install -g @anthropic/claude-code
npm install -g hlyr

---

## Per-Project Setup

# 1. Clone this repo into your project
git clone https://github.com/HarshaKothapalli7/harsha-claude-workflow

# 2. Set up the global thoughts/ symlink (one time per machine)
npx humanlayer thoughts init

# 3. Pull all 30 commands and 6 agents
humanlayer claude init --all

# 4. Open Claude Code
claude

---

## The 4 Phases

Phase 1  /research_codebase  ->  understand what exists  ->  thoughts/shared/research/
Phase 2  /create_plan        ->  plan what to build      ->  thoughts/shared/plans/
Phase 3  /implement_plan     ->  build one phase only    ->  your codebase
Phase 4  /validate_plan      ->  verify it works         ->  thoughts/shared/prs/

Rules:
- Run /context after every turn — never go past 60%
- Run /clear between every phase
- Never combine two phases in one context window
- All artifacts saved to thoughts/shared/ — nothing is ever lost

---

## Context Budget

| Context % | What to do                  |
|-----------|-----------------------------|
| 0 – 60%   | Work freely                 |
| 60 – 70%  | Run /compact                |
| 70 – 90%  | Finish thought, then /clear |
| 90%+      | /clear immediately          |

---

## What Is Included

| Path                  | Description                                     |
|-----------------------|-------------------------------------------------|
| CLAUDE.md             | Loads every session — rules, phases, budget     |
| STATUS.md             | Live phase and document tracking                |
| .claude/commands/     | 30 workflow commands from HumanLayer            |
| .claude/agents/       | 6 specialist subagents from HumanLayer          |
| thoughts/             | Symlinked globally to ~/thoughts/               |

---

## Agents Available

| Agent                   | Purpose                                      |
|-------------------------|----------------------------------------------|
| codebase-analyzer       | Reads and describes code without modifying   |
| codebase-locator        | Finds files relevant to a task               |
| codebase-pattern-finder | Identifies patterns across the codebase      |
| thoughts-analyzer       | Summarizes existing thoughts/ documents      |
| thoughts-locator        | Finds existing research and plans            |
| web-search-researcher   | Searches web and returns links               |

---

## Credit


Commands and agents: HumanLayer
https://github.com/humanlayer/humanlayer
