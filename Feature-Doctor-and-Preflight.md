# Doctor and Preflight

## What it is

`maestro doctor` runs a battery of preflight checks before maestro spends API credits or spawns sessions. It verifies that the host CLIs (`gh`/`az`, `git`) are installed and authenticated, that **every enabled agent provider** is reachable (CLIs on `PATH` for subprocess providers; endpoint + auth for HTTP providers), that a git remote is set, and that `maestro.toml` is present and parseable. The same battery runs automatically at the start of `maestro run` (skippable with `--skip-doctor`). Multi-agent validation was added in v0.25.0 (#550).

Checks live in [src/doctor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/doctor.rs); the CLI subcommand wrapper is in [src/commands/doctor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/commands/doctor.rs).

## When to use it

- After cloning the project for the first time, before your first `maestro run`.
- After upgrading Claude Code, `gh`, or `az` — to confirm the new version is on `PATH` and authenticated.
- Whenever `maestro run` fails with a "command not found" or "auth required" style error and you want a single command to identify which dependency is missing.
- In CI, as a fast smoke test that the runner has everything maestro needs.

## How to use it

```bash
maestro doctor
```

The output is a list of checks with a short status — `[OK]`, `[FAIL]`, or `[WARN]` — and a one-line message. Required failures cause a non-zero exit (suitable for CI). Optional failures (currently desktop-notification capability) emit warnings only.

The default check list:

| Check | Severity | What it verifies |
|-------|----------|------------------|
| `gh installed` | Required | `gh` binary is on `PATH` |
| `gh auth` | Required | `gh auth status` succeeds |
| `git installed` | Required | `git` binary is on `PATH` |
| `git user config` | Required | `user.name` and `user.email` are set |
| `git remote` | Required | The repo has at least one remote |
| `maestro.toml present` | Required | A parseable config file exists in the repo root |
| `agent <id>` | Required, per enabled provider in `[agents]` | Subprocess provider CLI on `PATH` (e.g. `claude`, `codex`, `qwen`, `opencode`) or HTTP provider endpoint reachable + auth env var set (e.g. Ollama, MiniMax). One row per enabled provider; see [[Multi-Agent Providers]] |
| `gh repo accessible` | Required (only if `gh auth` passed) | `gh repo view` succeeds for the current repo |

Azure DevOps repos add two more (only when `[provider] kind = "azure_devops"`):

| Check | Severity | What it verifies |
|-------|----------|------------------|
| `az cli` | Required | `az` binary plus the `azure-devops` extension |
| `az identity` | Required (only if `az cli` passed) | `az account show` succeeds |

`run_all_checks` returns a `DoctorReport`, which exposes `has_failures()` (any required check failed), `has_warnings()` (any check failed), and `failed_checks()` for downstream code that wants to surface the message in the TUI.

### Skipping preflight in `maestro run`

```bash
maestro run --skip-doctor --prompt "..."
```

Use this only when you've already run `maestro doctor` separately and want to skip the wall-clock overhead.

## Configuration

Doctor itself is not configurable — the checks are derived from your `[provider]` settings and the host environment. See `[[Configuration-Reference]]` for `[provider]`.

## Caveats / known limits

- Checks are synchronous and shell-based; on a slow network, `gh repo accessible` adds a second or two to the run.
- The doctor does not validate `claude` authentication — it only checks the binary exists. Run `claude` directly to confirm your account.
- Optional warnings do not block `maestro run` even when severity is `Optional`. Required failures do.
- `git user config` only checks that `user.name` and `user.email` are non-empty — it cannot tell whether the configured identity is the one you actually want for commits.

## Related

- `[[Feature-Multi-Provider-GitHub-Azure]]`
- `[[Feature-Sessions-and-Pool]]`
- `[[Feature-Self-Upgrade]]`
- `[[Configuration-Reference]]`
- `[[CLI-Reference]]`
