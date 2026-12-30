---
name: muse_memory_audit
description: Search, cite, audit and lint Muse native Markdown memory (MEMORY.md, daily notes, people/group pages, topic files) read-only with native tools. Use before answering about prior work/decisions, or for periodic memory health checks. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills muse-memory (original, MIT) WITHOUT its mboost binary.
---

# Muse Memory Audit (the user)
Native memory owns writes and standing context; this skill owns high-precision recall and auditing, strictly read-only. The upstream skill requires installing an `mboost` binary — not installed; use native memory_search/memory_get and direct file reads instead. No binary, no MCP, no index state.

## Recall workflow
1. Before answering about prior work, decisions, dates, people, preferences or schedules: search memory with 2-3 close phrasings, closest to the user's wording first. Never answer from seeming to remember.
2. Expand citations: read the full section around a hit (path + line range) before quoting; snippets guess, sections prove. People/group questions: read that page first.
3. Cite exact lines when reporting recalled facts; distinguish what he said, what Muse did, and what is still unconfirmed. Latest correction wins over older entries.
4. Counts/PR states/schedules/prices in memory are stale by default — recheck live before quoting or acting.

## Health audit (periodic or when drift suspected)
- Bloat: MEMORY.md carrying detail that belongs in topic files; duplicated facts across files.
- Stale open items: deadlines passed, "unconfirmed" items since resolved, superseded rules still stated as current (e.g. old X caps, stopped-then-reauthorized scopes).
- Rule drift / safety leaks: hard stops missing or contradicted; secrets or passcodes recorded (must never be — flag immediately, masked preview only).
- Broken references: topic files, paths, links that no longer exist.
- Near-duplicates and dormant notes.
Report findings with paths/lines and non-destructive fix hints; memory files are read-only for subagents — surface fixes in the report, never edit MEMORY.md/daily notes directly. Never overwrite memory, never upload it anywhere, redact credentials by default.
