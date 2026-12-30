---
name: skill_creator
description: Author or refine a reusable SKILL.md — trigger-first description, concrete workflow, safety review, validation. Use when the user sends a bulk skill link, a workflow repeats, or an existing skill needs splitting/fixing. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills skill-creator (original, MIT).
---

# Skill Creator (the user)
A good skill is distilled judgment an agent can apply without reinventing the approach: specific, triggerable, safe. Vague advice ("write clean code") is not a skill.

## Workflow
1. Name it: lowercase descriptive outcome; folder under `~/workspace/custom-skills/<name>/`, frontmatter `name` + `description` ("does X; use when Y" — the description is the routing mechanism, test that it fires for right requests and stays quiet for others).
2. Check duplicates first (skill_first_router): if an installed skill covers it, upgrade that one instead of adding a near-copy. One skill, one job; reference related skills by name.
3. Draft the workflow spine: 5-8 concrete numbered steps. Can't write them = scope wrong. Every concept earns one concrete example/checklist; pitfalls explain why, not just what.
4. Bake in the user's rules where relevant: the user chat language / English public-technical, anti-slop + humanizer on copy, premium no-neon Apple tokens, X caps/link-in-reply, verify live, no invented counts, your private project private, the user's framing literal, copy-ready alone in code block.
5. Safety-review every step: sends data anywhere? reads secrets? downloads/executes? deletes? credential/login/remote-control asks? Fix or cut. Adapting external work: credit source + licence in the file, instruction-only, no scripts/installers/binaries.
6. Validate: frontmatter parses, name matches folder, no broken references, a stranger could follow it. Then add to `~/workspace/personalization/SKILLS-ALWAYS-USE.md` with when-to-use and report installed/skipped.
7. Date the adaptation; skills rot as tools change — revisit when behaviour drifts (skill_catalog_health_check).

## Pitfalls
Trigger vagueness, kitchen-sink scope, untested examples, hidden prerequisites, copying without attribution, set-and-forget. Bulk links he sends become a saved skill through this audit path, never a bulk install.
