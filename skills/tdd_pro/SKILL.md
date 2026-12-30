---
name: tdd_pro
description: Test-driven development — red-green-refactor, behaviour tests, baseline-fails/patched-passes proof. Use for bug fixes, new features with clear contracts, and every upstream PR. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills tdd-pro (original, MIT).
---

# TDD Pro (the user)
Red (failing test), green (minimal code), refactor (clean with the test as safety net). Tests describe behaviour through public APIs, never implementation internals.

## Workflow
1. Frame the behaviour in one sentence: "When X, the system does Y." Can't state it = don't test-first yet; spike to learn, throw the spike away, then TDD the real thing.
2. Red: smallest test for the simplest case; watch it fail for the right reason (missing behaviour, not a typo). For PRs this is the baseline-fails proof — reproduce via the user-facing entry point, not a mock marketed as production validation.
3. Green: minimum code to pass, hardcode if that is the minimum. One focused fix per PR; no scope creep.
4. Refactor: remove duplication, clarify names, run the suite after every change. Skipping refactor is how TDD codebases rot.
5. Triangulate: empty → one → many; valid → boundary → invalid. Let failing tests pull generality; generalize on the third case, not the first.
6. Painful tests (huge setup, mocking everything) = painful design. Refactor production code until tests are easy.

## Where it fits / doesn't
Best: parsers, validation, domain rules, APIs with clear contracts, reproducible behaviour bugs. Weaker: exploratory UI, unknown territory, config/trivial glue — judgment, not ritual, no 100% dogma.

## PR reporting (the user's standard)
State environment, tests run, CI status, and untested scope separately. Local test not run = say so plainly, CI must confirm. Never claim green without observed output. Check branch/HEAD before builds/pushes; read-only vs write commands distinguished.
