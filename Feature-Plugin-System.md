# Feature: Plugin System

## What it is

Maestro's **plugin system** runs user-defined shell commands at well-known lifecycle hook points — when a session starts or completes, when tests pass or fail, when a PR is created, when context overflows, when the budget threshold trips, or when a file conflict is detected. Plugins are declared as `[[plugins]]` array entries in `maestro.toml` and execute sequentially. Maestro injects a set of `MAESTRO_*` context variables into each plugin invocation, but the child process **inherits the full parent environment** — see Caveats below.

Source: [`src/plugins/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/plugins/mod.rs) (`hooks.rs` defines hook points; `runner.rs` executes plugins).

## When to use it

- You want to push a Slack/Discord/email notification on `session_completed` or `pr_created` without baking it into maestro.
- You want to record per-session metrics into a local TSV/SQLite for later analysis.
- You want to auto-tag a PR with custom labels after creation.
- You want to vacuum stale worktrees on `session_completed`.
- You want a "kill switch" plugin on `budget_threshold` that pauses all queued sessions.

## How to use it

**Declare plugins** as array tables at the top of `maestro.toml`:

```toml
[[plugins]]
name = "slack-notify"
on = "session_completed"
run = "scripts/notify.sh '$MAESTRO_SESSION_ID' '$MAESTRO_COST_USD'"
timeout_secs = 30

[[plugins]]
name = "metric-log"
on = "tests_passed"
run = "echo \"$(date -u) $MAESTRO_SESSION_ID\" >> .maestro/passes.tsv"
```

The supported hook points are exhaustively listed in [`src/plugins/hooks.rs::HookPoint`](https://github.com/CarlosDanielDev/maestro/blob/main/src/plugins/hooks.rs):

| Hook point | Fires when… |
|------------|-------------|
| `session_started` | A session is spawned |
| `session_completed` | A session reaches a terminal state |
| `tests_passed` | Completion-gate tests succeed |
| `tests_failed` | Completion-gate tests fail |
| `budget_threshold` | The budget alert threshold trips |
| `file_conflict` | The file-claim system detects a write collision |
| `pr_created` | A PR is opened by maestro |
| `context_overflow` | A session crosses the overflow threshold and forks |

**Available environment variables** (defined in [`src/plugins/hooks.rs::HookContext`](https://github.com/CarlosDanielDev/maestro/blob/main/src/plugins/hooks.rs)):

`MAESTRO_SESSION_ID`, `MAESTRO_ISSUE_NUMBER`, `MAESTRO_COST_USD`, `MAESTRO_PR_NUMBER`, `MAESTRO_BRANCH`, `MAESTRO_FILES`, `MAESTRO_HOOK`, `MAESTRO_PLUGIN_NAME`. Custom keys you set from your config must start with the `MAESTRO_` prefix — the runner rejects anything else as a defense-in-depth measure (see `validate_env_var_name`).

## Configuration

See `[[plugins]]` in [[Configuration-Reference]]. Required keys: `name`, `on`, `run`. Optional: `timeout_secs` (per-plugin; defaults to the global plugin timeout).

## Caveats / known limits

- Plugins run **sequentially** within a hook point — a slow plugin blocks subsequent plugins for the same event. Keep them fast or set a tight `timeout_secs`.
- Plugins are executed with `sh -c "$run"`, so the command line is shell-interpreted. Be careful with quoting if any `MAESTRO_*` variable could contain whitespace (`MAESTRO_FILES` is comma-joined to avoid this).
- **Plugins inherit the full maestro process environment**, including any secrets in your shell (`GITHUB_TOKEN`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `SLACK_WEBHOOK`, `AWS_*`, etc.). The `MAESTRO_*` prefix rule is only a *config-side* validation: it restricts which custom keys you can inject through `[[plugins]]` config, NOT a sandbox of the child process. Treat plugin commands as fully trusted code with access to your secrets — do not run untrusted plugins.
- A failing plugin (non-zero exit) does **not** abort the session or block other hooks — it logs `success: false` and the result is captured for the dashboard.
- Hook firing is best-effort: if maestro crashes mid-session, hooks that should have fired may be skipped.

## Related

- [[Feature-Notifications-Desktop-and-Slack]] — the built-in alternative for chat notifications.
- [[Feature-Completion-Gates]] — gate failures fire `tests_failed` hooks.
- [[Feature-Context-Overflow-and-Forking]] — `context_overflow` hooks fire when the auto-fork triggers.
- [[Configuration-Reference]] — `[[plugins]]` schema.
