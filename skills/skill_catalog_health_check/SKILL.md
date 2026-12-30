---
name: skill_catalog_health_check
description: Audit the user's custom-skill catalog and personalization index for drift, duplicates, attribution gaps and safety-surface mismatches. Use weekly, after bulk skill additions, or when routing feels off. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills skill-catalog-health-check (original, MIT).
---

# Skill Catalog Health Check (the user)
The personalization index records what someone once believed was installed; the filesystem records what is. Never trust headline counts — count `~/workspace/custom-skills/` directly.

## Audit sequence (read-only first)
1. Inventory: list skill dirs with SKILL.md; separate authored/adapted originals from anything imported; count support files separately. Arithmetic check: total dirs = indexed + unindexed, no silent gaps.
2. Count drift: personalization/audit-file claims vs observed dirs; report exact tuples (surface, stated, observed, delta). Matching totals can hide compensating errors — check rows too.
3. Index parity both ways: skills missing from SKILLS-ALWAYS-USE.md (undiscoverable) and index entries missing on disk (dangling). Frontmatter check: name/description present, name matches folder (underscore convention here), no truncated descriptions.
4. Identity collisions: duplicate names, near-duplicate methods under different titles (dedupe by content), renamed folders with stale headers.
5. Attribution: every adapted skill credits source repo + licence + adaptation date; unknown stays `unknown`, never invent MIT from context.
6. Safety surface scan: installer/npx guidance, executable files, credential-path mentions, outbound transmission, destructive steps, instruction overrides. Triage defensive mentions ("never run installers") separately from imperative hits — don't inflate or suppress counts.
7. Routing check: does each skill's description fire for the right tasks and stay quiet otherwise? Every-post pipeline intact in personalization + raw_human_social_copy?
8. Report structured findings with counts/paths; fix in separate reviewable slices, smallest delta, cleanup/deletion only with the user's confirmation (muse_skill_manager rule). Re-run checks after each slice.

## Hard stops
Read-only during audit; never self-approve, fabricate provenance, or bulk-delete. A check that cannot run is `unverified` with the missing prerequisite named, never implied passed.
