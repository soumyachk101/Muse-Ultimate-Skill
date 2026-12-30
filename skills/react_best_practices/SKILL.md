---
name: react_best_practices
description: Idiomatic React/Next.js — component design, hooks discipline, state placement, server state, measured performance. Use when writing or reviewing React code (portfolio, your private project UI, your project, your job-search tool site). Adapted 2026-12-30 from aicodedecode/awesome-muse-skills react-best-practices (original, MIT).
---

# React Best Practices (the user)
UI = f(state). Most React pain comes from fighting the model: syncing state with effects, imperative DOM, state in the wrong place.

## Rules
- Derive, don't sync: if an effect only sets state from other state, compute during render. Effects synchronize with external systems (DOM, network, subscriptions), one job each, with cleanup.
- Hooks unconditional at top level; custom hooks extract logic, not hiding. exhaustive-deps is right more often than you are — missing dep = design smell, fix the design not the lint rule.
- State colocation: lowest component that needs it; lift only for genuinely shared state. Context for rarely-changing values (theme, auth), never as global state manager — frequent updates re-render every consumer; use a store with selectors.
- Server state is a cache (staleness, dedup, retries, invalidation): query library (React Query/SWR) over useEffect+fetch, which breeds race conditions and waterfalls.
- Composition over configuration: children/compound components beat 15-prop soup. Component that can't be named precisely has vague responsibilities.
- Keys are identity: stable ids, never index on reorderable lists or random values.
- Async states explicit: loading/error/empty/success per data boundary; error boundaries for crash isolation; Suspense placed deliberately.

## Workflow
1. Sketch state first: classify UI / shared / server / URL state before writing components.
2. Build bottom-up: pure leaves first, then composition.
3. Optimize with a profiler, not superstition: find the slow render, split/memoize/virtualize the measured hotspot. memo everywhere is a smell.
4. Review checklist: effect deps, derived-state-as-state, fetch-in-effect, index keys, prop drilling depth 5+, missing loading/error states.

## The user's surfaces
Pair with premium_ui_design + ui_ux_pro_max on any UI: Apple tokens, black surfaces, no neon, sidebar counts, copy-ready up front. your private project stays private — no public link/live/URL. Verify in the browser he named; never claim done before it is visible.
