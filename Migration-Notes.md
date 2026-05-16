# Migration Notes

> Breaking and behavior-changing edits between v0.17.0 and v0.28.0. Most are auto-migrated; this page calls out the ones worth knowing about.

Source of truth for full per-release detail: [CHANGELOG.md](https://github.com/CarlosDanielDev/maestro/blob/main/CHANGELOG.md). This page summarizes the migration-relevant items in one place.

## TL;DR

You don't have to manually edit `maestro.toml` or `maestro-state.json` to move from v0.16.x to v0.28.0. Maestro auto-migrates legacy files on first start. The notes below explain what changes you'll see and what to opt into.

## State store version field (v0.26.0, #665)

- `MaestroState` now carries an explicit `version: u32` field with `CURRENT_STATE_VERSION = 1`.
- Legacy state files (no `version` key) deserialize to `0` and migrate on first load.
- The `0 → 1` step is a structural no-op — no data loss, nothing to do.

If you script against `maestro-state.json`, expect a `version` field in new writes.

## `experimental.azure_devops` retired (v0.24.0, #471)

Azure DevOps is **stable by default**. The startup gate that printed "experimental, set `experimental.azure_devops = true`" is gone.

- If your `maestro.toml` still has `[experimental] azure_devops = true`, it's harmless but no-op — you can delete the key.
- AzDO is auto-detected from the git remote, same as GitHub. See [[Feature Multi-Provider GitHub and Azure|Feature-Multi-Provider-GitHub-Azure]].

## Multi-agent runtime (v0.25.0, #547 family)

Claude is still the default. Nothing breaks if you omit `[agents]` — Maestro still uses `[sessions].default_model`, `[sessions].permission_mode`, and `[sessions].allowed_tools` as before.

What's new:

- The `[agents]` table is now the recommended way to declare a default and per-provider settings.
- `maestro run --agent <id>` overrides per-session.
- See [[Multi-Agent Providers]] for the picker.

If you're on a single-agent (Claude) project today, you don't have to do anything.

## Agent graph view default-on (v0.26.0, #710)

`views.agent_graph_enabled = true` is the new default. A startup migration backfills the key into older `maestro.toml` files on first run.

- To keep the legacy panel layout, set `views.agent_graph_enabled = false` in `maestro.toml`.
- Toggle at runtime with `[g]`.
- See [[Feature TUI Dashboard|Feature-TUI-Dashboard]].

## Team orchestration (v0.26.0)

This is **additive**. Existing `[modes.*]` configs continue to work — but team presets are the recommended path for multi-agent flows. See [[Team Orchestration]].

Coexistence rules:

- `[modes.*]` stays supported. No deprecation warnings in v0.28.0.
- The roadmap calls out a future migration `assist` command that converts `[modes.*]` to team presets — not shipped yet.
- New work should prefer team presets.

## Template sync engine (v0.28.0)

If you forked or hand-edited `.claude/commands/*.md`, switch your edits to the **canonical** copies under `.maestro/templates/commands/` and run `maestro sync-templates` to regenerate the per-provider rendered output.

- Rendered files now carry an `AUTO-GENERATED` banner — editing them directly is rejected.
- CI runs `maestro sync-templates --check`; drift fails the build.
- See [[Template Sync Engine]] and [`docs/templates.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/templates.md).

## Sentinel-path migration for `/implement` (v0.20.x range)

Background, low-impact: `/implement` Step 2's `$GATE_LOG_DIR` sentinel moved from a hard-coded `/tmp/maestro-current-gate-dir` to an XDG-aware chain — `$XDG_RUNTIME_DIR` → `$HOME/.cache/maestro` → `${TMPDIR:-/tmp}`. The legacy `/tmp` path is still written for back-compat. If your scripts read this file directly, walk the same three-candidate chain (see Step 2 of `/implement`).

## `PendingPr.last_error` → `last_errors: VecDeque<String>`

State-file change handled by a `#[serde(from = "PendingPrLegacy")]` shim. Older state files migrate cleanly on load — no manual action.

## CI: per-issue `verify-issue-NNN.sh` retired

Cross-cutting CI now uses **tool-specific binding gates** wired into `.github/workflows/ci.yml` (e.g., `actionlint` for workflow YAML, `shellcheck` for shell scripts). The legacy per-issue verify scripts (`scripts/verify-issue-{485,507}.sh`) are gone. See `/implement` spec § "Binding-gate selection".

## What is *not* a migration

A few things called out so you don't waste time hunting:

- `claude --print --output-format stream-json` — Maestro still uses this internally for the Claude provider, but you don't invoke it. Wiki references to the bare CLI form are descriptive, not actionable.
- `[plugins]` schema — unchanged. Plugins from v0.16.x still load.
- TurboQuant compression — unchanged. `Ctrl+Q` still toggles it.

## See also

- [CHANGELOG.md](https://github.com/CarlosDanielDev/maestro/blob/main/CHANGELOG.md) — every release in full.
- [ROADMAP.md](https://github.com/CarlosDanielDev/maestro/blob/main/ROADMAP.md) — deferred items (versioned `extends`, migration `assist`).
- [[Configuration Reference]] — current full set of keys.
