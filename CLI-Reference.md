# CLI Reference

Complete reference for the `maestro` command-line interface, generated from [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs). Every public subcommand and flag is documented below; defaults are taken directly from the clap derive declarations.

```
maestro [GLOBAL FLAGS] <subcommand> [SUBCOMMAND FLAGS]
```

Run `maestro --help` for the abbreviated flag list, `maestro <subcommand> --help` for any single subcommand, or `maestro --version` for the build version.

## Global Flags

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--bypass-review` | flag | `false` | Auto-accept review corrections without per-suggestion confirmation. **DANGER: edits, commits, and pushes are applied without review.** Session-only — cannot be persisted to `maestro.toml`. See [[Feature-Bypass-Review-Mode]]. |

`--bypass-review` is `global = true`, so it works on every subcommand (in practice it only matters for `run`).

## `maestro run`

Spawn one or more agent sessions, either from a free-text prompt, from issue numbers, or from a whole milestone. The default provider is Claude unless `[agents].default` says otherwise — switch per-run with `--agent`.

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--prompt` | `-p` | string | — | Free-text prompt sent to the active agent provider. Mutually informative with `--issue`/`--milestone`. |
| `--issue` | `-i` | string | — | Comma-separated issue numbers (e.g., `--issue 42,43,44`). |
| `--milestone` | `-M` | string | — | Milestone (or AzDO iteration) name; fetches every open issue in it. |
| `--agent` | — | string | from `[agents].default` | Agent provider id to drive this run — one of the configured `[agents.<id>]` entries (e.g. `claude`, `codex`, `qwen`, `opencode`, `ollama`, `minimax`). See [[Multi-Agent Providers]]. |
| `--model` | `-m` | string | from config | Override the configured model (provider-specific — e.g. `opus`/`sonnet`/`haiku` for Claude, `qwen2.5-coder:7b` for Ollama). |
| `--mode` | — | string | from config | Session mode (`orchestrator`, `vibe`, `review`, or any custom mode declared in `[modes]`). New work should prefer [[Team Orchestration]] presets. |
| `--max-concurrent` | — | int | from config | Override `[sessions] max_concurrent`. |
| `--resume` | — | flag | `false` | Resume from previously persisted state after a crash. |
| `--skip-doctor` | — | flag | `false` | Skip preflight `doctor` checks (faster startup, less safety). |
| `--image` | — | path (repeatable) | — | Attach an image as visual context. Pass once per file. |
| `--once` | — | flag | `false` | Exit immediately when all sessions finish (CI mode; no completion-summary overlay). |
| `--continuous` | `-C` | flag | `false` | Auto-advance through all ready issues in a milestone; pause overlay on failure (`s` skip, `r` retry, `q` quit). |
| `--enable-flag` | — | string (repeatable) | — | Force-enable a feature flag (e.g., `--enable-flag ci_auto_fix`). See [[Feature-Plugin-System]] and `[flags]` in [[Configuration Reference]]. |
| `--disable-flag` | — | string (repeatable) | — | Force-disable a feature flag. |
| `--no-splash` | — | flag | `false` | Skip the startup splash screen. |

```
maestro run --milestone v0.17.0 --continuous
```

See [[Feature-Sessions-and-Pool]], [[Feature-Milestone-Mode-and-Continuous]], and [[Feature-Context-Overflow-and-Forking]].

## `maestro queue`

Print the queue of ready issues without launching anything. Reads `[provider] issue_filter_labels` to decide what counts as ready.

```
maestro queue
```

No flags. See [[Feature-Issue-Browser]] for the interactive equivalent.

## `maestro add <ISSUE_NUMBER>`

Add a single issue to the work queue manually (positional argument required).

```
maestro add 412
```

## `maestro status`

One-shot dump of current session state to stdout (no TUI). Useful in CI logs or for inspecting `maestro-state.json` from a terminal that cannot render the dashboard.

```
maestro status
```

## `maestro cost`

Print the spending report (per-session and total). Reads from the persisted state store.

```
maestro cost
```

See [[Feature-Cost-and-Token-Dashboards]] for the live in-TUI equivalent.

## `maestro team`

Multi-agent team orchestration (v0.26.0+). Composes implementer + reviewer + docs (and other roles) under one coordination primitive. See [[Team Orchestration]] for the narrative.

| Subcommand | Purpose |
|------------|---------|
| `maestro team list [--json]` | List all resolved presets across the three tiers (built-in → user → project). |
| `maestro team new <name> --extends <parent> [--implementer <id>] [--reviewer <id>] [--docs <id>] [--tier user\|project]` | Create a new preset extending an existing one. Writes to `~/.config/maestro/maestro/teams/<name>.toml` (user tier) or `<repo>/.maestro/teams/<name>.toml` (project tier). |
| `maestro team explain <name> [--json]` | Resolve and print the bindings (primitive, agent per role, mode, fallback). |
| `maestro team manage --list` | List user-tier presets with on-disk paths. |
| `maestro team launch <preset> --issue <N> [--yes]` | Launch a preset against an issue. `--yes` runs headless (no prompts; exits non-zero on any issue failure — ideal for CI). |

```
maestro team launch default-coder --issue 42 --yes
```

## `maestro sync-templates`

Render canonical slash-command specs from `.maestro/templates/` into per-provider directories (v0.28.0+). See [[Template Sync Engine]].

| Flag | Default | Description |
|------|---------|-------------|
| `--check` | `false` | Verify rendered outputs match what the canonical sources would produce. Non-zero exit on drift; CI uses this. |

```
maestro sync-templates           # regenerate
maestro sync-templates --check   # CI drift check
```

## `maestro init`

Generate `maestro.toml` in the current directory. With `--reset`, re-runs technology detection over an existing config and merges the detected defaults without overwriting customised keys (see [src/init/merge.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/init/merge.rs)).

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--reset` | flag | `false` | Re-run detection on an existing `maestro.toml`; merge new defaults, keep user customisations. |

```
maestro init --reset
```

See [[Configuration Reference]] for every field the generated file can contain.

## `maestro clean`

Remove orphaned worktrees left behind by crashed or killed sessions (see [src/session/worktree.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/worktree.rs)).

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--dry-run` | flag | `false` | Print what would be removed without actually deleting anything. |

```
maestro clean --dry-run
maestro clean
```

## `maestro logs`

View the per-session transcript log written by [src/session/logger.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/logger.rs).

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--session <ID>` | string | latest | Print the full log for a specific session UUID. |
| `--export <FILE>` | path | — | Export the selected log as JSON to the given path. |

```
maestro logs --session 9f3a1e7b-… --export out.json
```

## `maestro resume`

Resume an interrupted session from the saved state store. With no flags, Maestro lists resumable sessions and prompts.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--session <ID>` | string | — | Resume a specific session by UUID. |

```
maestro resume --session 9f3a1e7b-…
```

## `maestro test-slack`

Sends a test notification through the Slack webhook configured in `[notifications] slack_webhook_url`. No flags. Returns non-zero on failure.

```
maestro test-slack
```

See [[Feature-Notifications-Desktop-and-Slack]].

## `maestro completions <SHELL>`

Emit shell-completion scripts to stdout. The positional argument accepts `bash`, `zsh`, `fish`, `elvish`, or `powershell`.

```
maestro completions zsh > /usr/local/share/zsh/site-functions/_maestro
```

## `maestro doctor`

Run the preflight environment check. Verifies that `claude`, `gh` (or `az`), and `git` are installed and authenticated; warns on missing `maestro.toml`. Exits non-zero if any required check fails — see [src/doctor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/doctor.rs) and [src/commands/doctor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/commands/doctor.rs).

```
maestro doctor
```

See [[Feature-Doctor-and-Preflight]].

## `maestro adapt`

Onboard an existing project to the maestro workflow: scan structure, generate a roadmap, and (unless suppressed) create GitHub issues from the analysis.

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--path` | `-p` | path | `.` | Project root to scan. |
| `--dry-run` | — | flag | `false` | Preview the plan without making any changes. |
| `--no-issues` | — | flag | `false` | Run the analysis and roadmap, but do not create GitHub issues. |
| `--scan-only` | — | flag | `false` | Run only Phase 1 (project scanning); emit profile JSON to stdout. |
| `--model` | `-m` | string | from config | AI model used for analysis and planning. |
| `--source` | — | enum | `local` | Where the PRD lives: `local`, `github`, `azure`, or `both`. |

```
maestro adapt --path /work/legacy-app --dry-run
```

See [[Feature-Adapt-Pipeline]].

## `maestro prd`

Generate a Product Requirements Document from project analysis.

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--path` | `-p` | path | `.` | Project root used as input. |
| `--model` | `-m` | string | from config | AI model used for analysis and generation. |
| `--force` | — | flag | `false` | Overwrite an existing PRD without confirmation. |
| `--source` | — | enum | `local` | Where to publish the PRD: `local`, `github`, `azure`, or `both`. |

```
maestro prd --source github --force
```

See [[Feature-PRD-Generation]].

## `maestro sanitize`

Static analysis pass that surfaces dead code, smells, and refactor candidates. Phase 1 (deterministic checks) always runs; Phase 2 (AI analysis) can be skipped.

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--path` | `-p` | path | `.` | Path to scan. |
| `--output` | `-o` | enum | `text` | `text`, `json`, or `markdown`. |
| `--severity` | `-s` | enum | `info` | Minimum severity to report: `critical`, `warning`, `info`. |
| `--skip-ai` | — | flag | `false` | Skip the AI-powered Phase 2 analysis. |
| `--model` | `-m` | string | from config | AI model for Phase 2. |

```
maestro sanitize --path src/ --severity warning --output markdown > sanitize-report.md
```

See [[Feature-Sanitize]].

## `maestro turboquant <ACTION>`

Group of TurboQuant compression utilities. Currently exposes `benchmark`.

### `maestro turboquant benchmark`

Run vector-quantization benchmarks (PolarQuant, QJL, TurboQuant) on synthetic vectors.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--dim` | int | `768` | Vector dimensionality. |
| `--count` | int | `10000` | Number of vectors to benchmark. |
| `--bits` | int | `4` | Quantization bit width (1-8). |
| `--output` | enum | `text` | `text` or `json`. |

```
maestro turboquant benchmark --dim 1024 --bits 4 --output json
```

See [[Feature-TurboQuant-Compression]].

## Hidden subcommands

`maestro mangen <OUT_DIR>` exists for packaging only and is hidden from `--help` (`#[command(hide = true)]` in [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs)). It is not part of the public surface and is intentionally omitted from this reference.

## Cross-references

- [[Configuration Reference]] — every TOML key the CLI flags can override.
- [[Keyboard Shortcuts]] — shortcuts inside the running TUI.
- [[Architecture]] — how each command maps to the internal pipeline.
