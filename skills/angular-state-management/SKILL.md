---
name: angular-state-management
description: Choose and implement Angular state using signals and RxJS according to state ownership; subscription hygiene.
---


# Angular State Management

**Stance:** signals + RxJS + feature services/facades are the default. **Do not introduce NgRx/NGXS/Akita (or another global store) as a new default.** If the project already has one, preserve and follow it. Proposing a new store requires explicit approval and a written reason: what state, who shares it, why a service with signals cannot own it.

## Choose by ownership
| State | Owner |
|---|---|
| Component-local synchronous UI state | signals (or existing local pattern) |
| Async streams, cancellation, events, websockets | RxJS |
| Cross-component within a feature | feature service/facade with signals |
| Cross-route app-wide (auth session, locale, theme) | core service with signals |
| Large app-wide with existing store | preserve the existing store |

## Subscription hygiene (named patterns, not advice)
Preference order:
1. Template consumption: async pipe / signal from `toSignal()`.
2. `takeUntilDestroyed()` in an injection context:
   ```ts
   private readonly destroyRef = inject(DestroyRef);
   ngOnInit(): void {
     this.service.stream$
       .pipe(takeUntilDestroyed(this.destroyRef))
       .subscribe(/* … */);
   }
   ```
3. Explicit `Subscription` + `ngOnDestroy` only where the above cannot apply (legacy Angular version) — and say why.
Banned: bare `.subscribe()` with no teardown; nested subscribes (compose with `switchMap`/`combineLatest`/`forkJoin`); data-loading in constructors.

## Rules
- State lives as close to its owner as possible; derived state is `computed`, never a second stored copy.
- Define who creates, updates, resets, and destroys each piece of state.
- Signal↔observable interop only at a named boundary (`toSignal`/`toObservable`), not scattered conversions.
- Real-time streams (websockets): one connection owner, reconnect/backoff policy, and a defined stale-data state in the UI.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

- Grep the diff for `.subscribe(` and confirm each has a teardown story.
