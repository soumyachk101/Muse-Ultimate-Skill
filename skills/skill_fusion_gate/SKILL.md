---
name: skill_fusion_gate
description: Upgrade gate for skills/tools — a new version replaces the old only when evidence shows strictly better, with rollback rehearsed. Use when adopting a new skill that overlaps an installed one, merging skill versions, or retiring a workflow. Adapted 2026-12-30 from Jonnyhlkw/muse-skill-fusion "Bailian" (MIT, 20 stars at check).
---

# Skill Fusion Gate (the user)
Upstream ships merge_gate.py (15 machine gates). Adapted instruction-only: script NOT installed/run; gates applied as checklist. Prefer what exists, wrap don't replace, keep only when strictly better, roll back when it doesn't win.

## Workflow
1. Inventory: what installed skill/tool already does this job? (skill_first_router + muse_skill_manager). No incumbent = normal skill_creator audit path.
2. Dual audit: old vs new on trigger fit, workflow steps, safety surface (scripts/tokens/login), licence, the user-specific rules baked in (anti-slop, premium no-neon, caps, verify-live).
3. Isolated trial: run new version on 2-3 real past tasks, compare outputs side by side; check symbol/contract breaks — renamed triggers, dropped rules, changed output format.
4. Strictly-better test: wins on quality AND no regression on safety/rules/format. Tie = keep old. One flashy win + one silent regression = reject.
5. Wrap-and-merge: fold only the winning parts into the incumbent SKILL.md, credit upstream + licence, keep old version recoverable (git/file copy) until proven in live use.
6. Ledger: record decision, evidence, date in SKILLS-ALWAYS-USE.md; observe next few uses; roll back immediately if behaviour drifts.
7. Never bulk-swap a library; one gate per skill. Cleanup/deletion only with the user's confirmation.
