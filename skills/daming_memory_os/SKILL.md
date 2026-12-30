---
name: daming_memory_os
description: Mistake-to-playbook memory discipline — record corrections as reusable rules, version playbooks, retire stale rules, native memory stays canonical. Use after a correction repeats, when a workflow rule changes, or auditing memory conflicts. Adapted 2026-12-30 from dylanma8232-art/Daming-OS (CC BY-NC-SA 4.0, 46 stars at check).
---

# Daming Memory OS (the user)
Upstream is a Python MCP memory server (setup.py, local store). Adapted instruction-only: no MCP, no package installed, no second memory store. Muse native memory is the canonical record; this skill is the correction discipline on top of hard_lessons_memory + muse_memory_audit. CC BY-NC-SA: personal use, attribution kept here.

## Workflow
1. Current instruction wins. Native memory (MEMORY.md/topics) is truth; any playbook note conflicting with it is stale — surface the difference, retire the old value, never silently copy daily facts into a second store.
2. Mistake made or correction received: write the reusable rule, not just the incident — trigger, wrong move, right move, how to verify. One rule per lesson, dated.
3. Playbook versioning: when a rule changes (schedule caps, scopes, formats), replace in place with date + reason; keep superseded rule visible as history only where confusion is likely.
4. Reuse: before a task type that failed before, recall its playbook rule explicitly and apply it; after, report success/failure against that rule.
5. Write gate: memory writes that change standing behaviour get shown to the user (target, summary, impact) when they go beyond recording what he just said.
6. Audit: periodic conflict check via muse_memory_audit; duplicate/contradicting rules merged, cleanup only with the user's confirmation.
7. Never record secrets, passcodes, tokens or credentials in any playbook.
