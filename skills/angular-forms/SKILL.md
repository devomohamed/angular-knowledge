---
name: angular-forms
description: Build typed Angular forms with validation, error display, server-error mapping, and safe payload mapping.
---


# Angular Forms

**Tiers:** T1 add/fix fields in an existing form; T2 new form flow — define model, validation, payload contract, and error display before templates.

## Procedure
1. Inspect existing form strategy and shared controls; reuse them.
2. Reactive Forms for complex, dynamic, multi-step, or heavily validated forms; typed forms where the Angular version supports them.
3. Validators live with the form/domain rule; cross-field rules are group validators, not template logic.
4. Error display: every control has a programmatic label; errors are associated (`aria-describedby`), shown after touch/submit per project convention, and localized when the app is localized — never hardcoded message strings.
5. Server validation errors map back to controls by field name; unmapped errors surface once at form level. Client validation never replaces server rules.
6. Normalize at the boundary (trim, dates, numbers, empty-vs-null) before building the payload/FormData. Payload type is explicit; no spreading raw form value into an API call unexamined.
7. Files: type, size, count, preview URL lifecycle (revoke object URLs), upload contract, failure retry.
8. Multi-step: step ownership, cross-step validation, persistence/resume, and what happens on refresh — decided before building, not discovered after.
9. Never persist secrets/sensitive values to localStorage by default.

## Test states
Invalid, pending (async validators), disabled, reset, cross-field, server-error mapping, submit-in-flight (double-submit guard).

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.
