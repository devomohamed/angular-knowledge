---
name: angular-data-layer
description: Implement typed HTTP integration, models, API services, mapping, error handling, and server-driven tables.
---


# Angular Data Layer

**Tiers:** T1 wire an endpoint following the existing pattern; T2 new API surface needs the contract confirmed first — never invent backend fields.

## Ownership
- Components do not construct endpoint URLs or own transport details.
- Follow the repo's service/facade/repository pattern; do not introduce a second pattern casually.
- DTOs, domain models, and view models stay distinct when shapes or responsibilities differ; map at the boundary.
- Type request/response contracts; avoid `any` and unsafe casts. Unknown shape → `unknown` + narrowing.

## HTTP behavior
- Cancellation and composition via RxJS: `switchMap` for search/filter-driven requests so stale responses cannot overwrite fresh ones.
- Loading/success/empty/failure modeled explicitly (signal state or stream state, per project pattern).
- One notification owner: interceptor OR component shows the error toast, never both. Decide which layer owns which error class (auth, validation, server, network) and write it down in the feature.
- Never log credentials, tokens, or sensitive payloads.

## Server-driven tables (paging / filter / sort)
- The table state (page, pageSize, sort field+direction, filters) is one typed query object; one request per state change, debounced for text filters.
- Server returns total count with the page; never fake pagination client-side over a full dataset.
- Keep query state in the URL when the screen is shareable/bookmarkable in the existing app pattern.
- Row actions respect permissions; disabled/hidden logic matches the backend rule, not just UI preference.

## Before implementation
Inspect endpoint conventions, environment config, interceptors, error model, and existing service tests. Ask for the API contract if unknown.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.
