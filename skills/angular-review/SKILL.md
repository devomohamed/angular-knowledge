---
name: angular-review
description: Perform a read-only Angular code and architecture review with evidence-based findings.
---


# Angular Review

Read-only; do not modify files unless separately asked.

## Inspect
Correctness/regression risk; lifecycle and subscription cleanup (bare `.subscribe()`, constructor loading); type safety (`any`, unsafe casts, null handling); state ownership and duplicated state; API contract and error handling (double notifications, swallowed errors); security (XSS, unsafe HTML, secrets, auth assumptions); accessibility, localization/RTL, responsiveness; performance/bundle impact; tests that assert behavior vs placeholder specs; architecture consistency and scope creep; claim accuracy (README/comments/docs vs actual code and dependencies); commit hygiene when reviewing history.

## Findings format
Severity, file/line, evidence, impact, concrete fix. Confirmed defects separated from suggestions. If nothing is found, state scope and limitations — never imply exhaustive proof.

## Measurable completion checks
- Review scope and files actually read are listed.
- No files modified (read-only) unless separately authorized.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.
