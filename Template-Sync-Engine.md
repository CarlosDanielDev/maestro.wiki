# Template Sync Engine

> Canonical command specs in `.maestro/templates/`, rendered per-provider via `maestro sync-templates`. SHA-256 lockfile, CI drift check, byte-identical regression baselines. Shipped in **v0.28.0**.

This page is the **narrative**: why the engine exists, how to recognize when you're editing the wrong file, and how it changes day-to-day workflow. For the reference (placeholder vocabulary, per-provider rules, troubleshooting), read [`docs/templates.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/templates.md).

## Why

Pre-v0.28.0, every slash command (`/implement`, `/pushup`, `/simplify`, `/plan-feature`, etc.) lived as separate files under each provider directory — `.claude/commands/`, `.codex/commands/`, and so on. Two consequences:

1. **Premises duplicated.** TDD-cycle, DOR rules, dependency graph rules — these had to be re-stated per provider, and silently drifted.
2. **Each new provider re-authored every command.** Adding Codex meant porting all the Claude slash commands by hand.

The template sync engine fixes both:

- **One canonical source.** `.maestro/templates/commands/<name>.md` plus shared fragments under `.maestro/templates/core/`.
- **Per-provider rendering rules.** `src/templates/provider_rules/<provider>.rs` defines how each provider expands `{{INVOKE_SUBAGENT}}`, `{{HOOK_GATE}}`, `{{INCLUDE}}`, `{{SUBAGENT_LIST}}`, `{{SKILL}}`.
- **Drift detection.** `maestro sync-templates --check` runs in CI and rejects PRs where the rendered artifact diverges from what the canonical source would produce.

## The rule you must remember

> Never edit a rendered file. It carries an `AUTO-GENERATED` banner at the top.

If you change `.claude/commands/implement.md` directly, the next `sync-templates --check` will fail your PR. Edit `.maestro/templates/commands/implement.md` instead, then run `maestro sync-templates` and commit both.

This applies to every file the engine renders — currently `.claude/commands/*.md` for the Claude provider and the equivalent per-provider paths.

## Daily workflow

```bash
# 1. Edit canonical source
$EDITOR .maestro/templates/commands/implement.md

# 2. Re-render
maestro sync-templates

# 3. Verify (also what CI runs)
maestro sync-templates --check

# 4. Commit canonical + rendered together
git add .maestro/templates/commands/implement.md .claude/commands/implement.md
git commit -m "feat(templates): tighten DOR gate wording"
```

## What the engine ships

- **Five canonical commands** authored in v0.28.0: `/implement`, `/pushup`, `/plan-feature`, `/simplify`, and supporting helpers.
- **Core fragments** under `.maestro/templates/core/` for premises, TDD-cycle, dependency-graph — included via `{{INCLUDE path="core/<name>.md"}}` to keep one source of truth.
- **Three provider rule sets** at launch: Claude (subprocess), Codex (subprocess), HTTP-generic (covers Ollama + MiniMax). Qwen and OpenCode use Claude-compatible rules until they get bespoke rules.
- **Manifest** (`.maestro/templates/manifest.toml`) — placeholder validation hints + subagent registry source of truth for `{{SUBAGENT_LIST}}`.
- **SHA-256 lockfile** — pins rendered output hashes so reviewers can spot silent template-engine regressions.
- **Byte-identical regression tests** in `tests/templates_render.rs` — every rendered output is locked.

## HTTP-provider runtime injection

For HTTP providers (Ollama, MiniMax), the rendered template isn't delivered via a CLI flag — there's no CLI. Instead, when a `DirectUser` session has an `active_command`, `SessionPool::try_promote` consults a `RenderedTemplateStore` to inject the pre-rendered template body into the session prompt after the knowledge-base push and before TurboQuant compaction. Subprocess providers don't need this — their CLIs handle template delivery natively.

## When you add a new command

1. Create `.maestro/templates/commands/<name>.md` (Markdown + `{{...}}` placeholders).
2. Register it in `src/commands/sync_templates/`.
3. Add a byte-identical assertion in `tests/templates_render.rs`.
4. Run `maestro sync-templates`. Commit canonical + rendered.

Per-provider quirks (table format differences, sub-task headers, link rules) belong in the rule files, not the canonical source.

## CI

`.github/workflows/ci.yml` runs `maestro sync-templates --check`. Drift fails the build. Re-running `maestro sync-templates` locally and committing fixes it. Don't `--no-verify` past it.

## See also

- [`docs/templates.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/templates.md) — full reference: placeholders, per-provider rules, troubleshooting.
- [[Contributing]] — workflow for editing canonical sources.
- [[Migration Notes]] — what changes for forks that hand-edited `.claude/commands/*.md`.
