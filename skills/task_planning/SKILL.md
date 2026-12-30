---
name: task_planning
description: Plan multi-step or multi-agent work before executing — decompose, sequence, handoff contracts, checkpoints, success criteria. Use for complex tasks, parallel subagents, long-running work that must survive interruption. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills planning (original, MIT).
---

# Task Planning (the user)
Agents execute well and plan poorly without structure. Plan once, execute many; the plan is a file, never only chat.

## Workflow
1. State the goal in one paragraph: outcome, constraints, non-goals. Include the user's hard stops up front (caps, private your private project, no pinging reviewers, the user's-browser rule, hold points where he approves).
2. Decompose into agent-sized steps: clear input, clear output, verifiable done-ness. "Research the market" is not a step.
3. Sequence by dependency; parallelize only truly independent steps (he likes 3-4 tabs/agents where possible — never claim parallel work that is not verified running).
4. Assign each step to the right agent/skill (skill_first_router); note context each needs.
5. Handoff contracts: exact artifact, format, path, key facts. Vague handoffs are where multi-agent work dies; subagents do not inherit transcript.
6. Checkpoints before irreversible/expensive/public steps; success criteria per step and overall, stated before execution.
7. Failure branches for risky steps: retry once, fallback, or escalate to the user with the concrete blocker. Blocked ≠ nothing happened — verify before repeating a side effect.
8. Execute with tracking; update plan status as steps land; blocked steps noted with cause, never silently skipped.
9. Close out: verify success criteria live, report links/files, record lessons (hard_lessons_memory).

## Pitfalls
Planning forever (timebox it), oversized steps, no checkpoints, ignoring dependencies, plan living only in scrollback. Small task = small plan; ceremony scales with risk.
