---
name: angular-testing
description: Write useful Angular unit/integration tests with the project's runner; quality gates (lint, CI).
---


# Angular Testing & Quality Gates

**Tiers:** T1 focused tests for the change; T2 feature tests + gate check; T3 migration needs the suite green before and after.

- Detect the actual runner (Vitest / Karma-Jasmine / Jest / Playwright / Cypress) from config and scripts; follow the existing setup. Do not introduce a second runner.
- Test observable behavior and public contracts, not private implementation. Ban placeholder specs ("should create" with no behavior) in new code; a generated stub is not coverage.
- Cover the states the change touches: success, error, empty, loading, validation, permissions, edge cases.
- Mock network boundaries; do not mock every internal helper into meaninglessness.
- Deterministic tests: control time, randomness, and async; no sleeps as synchronization.
- Never weaken assertions to make a test pass; a failing test after a change is information.
- Run narrow tests first, then broader checks when feasible. Report tests not run and environment blockers explicitly.

## Quality gates
- If lint exists, it runs on the diff; if it does not exist, say so in the handoff instead of implying cleanliness.
- CI should run lint + test + build; if CI does not, flag it as a gap (fixing CI is its own approved task, not a drive-by).

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.
