# Angular Knowledge

A portable, multi-agent engineering knowledge system for Angular projects: one shared source of truth for engineering rules, task skills, agent roles, workflows, and project configuration, with adapters for six coding agents (GitHub Copilot, Claude Code, Codex, Cursor, Gemini CLI, OpenCode).

## Who this is for

- Angular developers who use AI coding agents and want consistent, project-aware output instead of generic generated code.
- Teams that want the same engineering contract applied regardless of which agent a developer opens.
- It assumes an existing Angular codebase with its own conventions. It discovers and preserves those conventions; it does not impose a template architecture on a working project.

## How it works

1. **Always-on contract** (`core/ALWAYS-ON.md`) — non-negotiable rules loaded for every task.
2. **Task tiers** (`core/TASK-TIERS.md`) — every request is classified T0–T3 so a label change does not pay the same discovery cost as a new feature.
3. **Router skill** (`skills/angular-knowledge/SKILL.md`) — selects the smallest relevant skill set.
4. **Task skills** (`skills/`) — 17 focused procedures (forms, data layer, state, routing, localization, testing, review, …).
5. **Agent roles + workflows** (`agents/`, `workflows/`) — analyst → architect → implementer → tester → reviewer, run by subagents when the host supports them, sequentially otherwise.
6. **Project config** (`angular-knowledge.yaml`, from `templates/`) — detected facts about the target project, with a fingerprint so fresh config skips re-discovery.

## Install (manual, until the installer phase)

See [`docs/INSTALL.md`](docs/INSTALL.md). In short: copy this pack into `.angular-knowledge/` inside your Angular repo, copy your host's adapter entry point to the repo root, then ask the agent to run discovery and generate `angular-knowledge.yaml`. All internal references point at `.angular-knowledge/…` so nothing collides with your project files.

## Supported agent integrations

| Host | Entry point you copy to repo root | Reads |
|---|---|---|
| GitHub Copilot (VS Code) | `.github/copilot-instructions.md` | `.angular-knowledge/core/…`, `.angular-knowledge/skills/…` |
| Claude Code | `CLAUDE.md` | same |
| Codex | `AGENTS.md` | same |
| Cursor | `.cursor/rules/angular-knowledge.mdc` | same |
| Gemini CLI | `GEMINI.md` | same |
| OpenCode | `AGENTS.md` | same |

> Compatibility note: the shared Markdown skills are portable. Native plugin manifests, hooks, and automatic multi-agent delegation differ by host and must be validated against each host's current version. This pack uses portable instruction/skill entry points rather than claiming identical runtime behavior everywhere.

## Design principles

1. **Discover before deciding.** Inspect the real project before selecting libraries or changing architecture.
2. **Preserve working contracts.** Do not replace existing infrastructure merely because another pattern is preferred.
3. **Scoped changes.** Do not refactor unrelated files.
4. **Evidence-based completion.** Report commands run, results, skipped checks, and unresolved issues.
5. **No fabricated verification.** A successful build is not proof of visual fidelity, accessibility, or runtime behavior.
6. **Right-sized process.** Task tiers keep small tasks cheap.

## Honest limits

- This is guidance for agents, not a compiler: an agent can still ignore it. The measurable completion checks in each skill exist so drift is visible in the diff and the handoff report.
- Adapter behavior is not identical across hosts and is not yet validated against every host version.
- There is no installer script yet; installation is manual copy (documented in `docs/INSTALL.md`), and copied packs can go stale — check the version stamp in `.angular-knowledge/VERSION` against this repo.
- No benchmark results are claimed yet. Whether this pack measurably improves agent output on your codebase is something to verify with the task-benchmark approach described in `tests/README.md`.

## Repository structure

```text
angular-knowledge/
├── core/          # Always-on contract, discovery protocol, task tiers
├── skills/        # 17 portable, task-scoped skills
├── agents/        # 5 role definitions
├── workflows/     # Feature implementation, design-to-code
├── adapters/      # Host entry-point templates (6 hosts)
├── templates/     # angular-knowledge.yaml template
├── schemas/       # Config JSON Schema (strict)
├── docs/          # Install guide
└── tests/         # Validation strategy
```

## Configuration

See `templates/angular-knowledge.yaml` and `schemas/angular-knowledge.schema.json`. The schema is strict: enums and types are validated, so `angular_version: banana` fails.

## License

MIT.
