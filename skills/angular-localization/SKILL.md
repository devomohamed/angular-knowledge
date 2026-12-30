---
name: angular-localization
description: Maintain translations, locale formatting, RTL/LTR, and accessible localized UI.
---


# Angular Localization

**Tiers:** T0 string change = update every locale file in the same diff; T1 new screen strings; T2 new language/RTL support is a feature, plan it.

- Detect and use the project's existing library and resource format; do not add a second i18n system.
- Never hardcode user-facing strings when localization is active — including validation messages, toasts, table headers, and aria-labels.
- All locale files stay in sync in the same change; preserve key naming conventions; no orphan keys left behind.
- Do not translate identifiers, API enums, or persisted machine values.
- Locale-aware date/number/currency formatting via the platform/library, not hand-rolled string building.
- Logical CSS properties (`margin-inline`, `padding-inline`, `inset-inline`, `text-align: start`) over left/right assumptions.
- RTL verification: layout mirroring, directional icons, tables, forms, drawers/menus opening direction, number/date rendering inside RTL text.
- No concatenating translated fragments; use interpolation/pluralization the library supports.
- Generated translation artifacts are regenerated with project tooling, not hand-edited.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

- Key parity check across locale files for every key added/removed.
