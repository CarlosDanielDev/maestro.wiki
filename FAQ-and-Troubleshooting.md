# FAQ and Troubleshooting

Common problems and how to debug them. If your situation isn't here, open an [issue](https://github.com/CarlosDanielDev/maestro/issues).

## Setup

### `maestro doctor` says my agent provider is missing

Maestro is multi-agent as of v0.25.0. The doctor row depends on which provider is enabled in `[agents]`:

- **Subprocess providers** (`claude`, `codex`, `qwen`, `opencode`): the named CLI must be on `PATH`. For Claude, install from [claude.ai/claude-code](https://claude.ai/claude-code), then verify with `which claude` and `claude --version`. Same pattern for the others.
- **HTTP providers** (`ollama`, `minimax`): the configured `base_url` must be reachable and the auth env var (`MINIMAX_API_KEY` for MiniMax, none for local Ollama) must be set.

If `which <cli>` returns nothing after install, the binary isn't on the shell `PATH` Maestro inherits — add the install directory to `PATH` in your shell rc file, restart the shell, and re-run `maestro doctor`. See [[Multi-Agent Providers]] for per-provider install pointers.

### My Ollama / MiniMax agent fails to start

These are HTTP providers and don't go through a CLI. Check:

1. `base_url` in `[agents.<id>]` is reachable (`curl -sS $BASE_URL/v1/models` for an OpenAI-compatible endpoint).
2. For MiniMax, the env var named in `api_key_env` is exported and non-empty.
3. The configured `model` exists on the endpoint (`ollama list` locally; the MiniMax dashboard for cloud).

When a session-launched template fails to inject, check [[Template Sync Engine]] § "HTTP-provider runtime injection".

### `gh` failing with auth errors

Run `gh auth login` interactively. Maestro detects auth failure messages from `gh` and surfaces them through [`is_gh_auth_error`](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/github/client.rs). Auth tokens occasionally expire; if commands worked yesterday and fail today, re-run `gh auth login`.

### Azure DevOps: how do I authenticate?

Run `az login`, then set the provider in `maestro.toml`:

```toml
[provider]
kind = "azure_devops"
organization = "https://dev.azure.com/MyOrg"
az_project = "MyProject"
```

`maestro doctor` will then add an `az cli` and `az identity` check to the report. See [[Multi-Provider GitHub and Azure|Feature-Multi-Provider-GitHub-Azure]].

### My `maestro.toml` keeps getting "overwritten" by `init --reset`

It doesn't — `init --reset` is non-destructive. The merge logic in [`src/init/merge.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/init/merge.rs) adds missing keys and updates auto-detected values, but never overwrites a key you've explicitly set. If you suspect otherwise, `git diff maestro.toml` will tell you exactly what changed.

## Sessions

### My session got stuck in PAUSED — how do I resume?

Press `r` in the dashboard to send `SIGCONT` to all paused sessions, or use `maestro resume --session <id>` from the CLI. Sessions enter `PAUSED` only via explicit user action (`p`); they don't pause on their own.

### Sessions hit context overflow

Auto-fork is on by default. When a session approaches the configured threshold (default 70%), Maestro spawns a continuation session with a structured handoff prompt and stops the current one. Tune the behavior under `[sessions.context_overflow]`:

```toml
[sessions.context_overflow]
overflow_threshold_pct = 70
auto_fork = true
commit_prompt_pct = 50
max_fork_depth = 5
```

If forks aren't enough, enable [[TurboQuant Compression|Feature-TurboQuant-Compression]] for KV-cache compression.

### PR creation failed; what now?

Failed PRs land on the `pending_prs` retry queue. Open the dashboard, focus the affected session, and retry. From the CLI you can re-run with the same arguments — Maestro is idempotent on the issue label state. Persistent failures usually mean a transient `gh` auth issue or a CI pre-commit hook conflict; check `maestro logs --session <id>`.

### Continuous mode keeps pausing

Continuous mode (`-C`) pauses on session failure and shows a `[s] skip / [r] retry / [q] quit` overlay. This is intentional — it keeps a single bad issue from poisoning the rest of the milestone. Pick `s` to skip and continue. The status bar tracks `current / completed / skipped`.

### Worktree won't clean up

```bash
maestro clean --dry-run   # see what would be removed
maestro clean             # actually remove
```

Stale worktrees usually mean a process exit during teardown. `maestro clean` reads the state file, prunes git worktrees that no longer have an active session, and removes lock files.

## TUI

### The TUI shows blank icon boxes

Your terminal font lacks the glyphs Maestro draws. Either install a Nerd Font and configure your terminal to use it, or fall back to ASCII icons:

```toml
[tui]
ascii_icons = true
```

Icon resolution is in [`src/icons.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/icons.rs) and the runtime mode in [`src/icon_mode.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/icon_mode.rs).

### How do I disable the mascot?

```toml
[tui]
show_mascot = false
```

See [[Mascot|Feature-Mascot]] for the available styles.

### F-key bar shows weird colors

Themes are configurable. Set a preset under `[tui.theme]` (e.g. `preset = "retro"`) or override individual entries (`fkey_badge_bg`, `fkey_badge_fg`) under `[tui.theme.overrides]`. See [[Configuration Reference]].

## Costs and gates

### Budget alert: how to silence it?

The alert fires at the configured percentage of `[budget].total_usd` or `[budget].per_session_usd`. Either raise the cap or relax the threshold:

```toml
[budget]
per_session_usd = 10.0
total_usd = 100.0
alert_threshold_pct = 95
```

### CI auto-fix won't trigger

Enable both the feature flag and the gates option:

```toml
[flags]
ci_auto_fix = true

[gates.ci_auto_fix]
enabled = true
max_retries = 3
```

If you've enabled both and it still won't run, check the activity log for a flag-resolution line — flags can be overridden at runtime via `--enable-flag` / `--disable-flag` and are evaluated per-session.

### A required gate keeps failing — can I make it advisory?

Set `required = false` on that gate command. The session then transitions to `COMPLETED` despite the gate failure, and the gate result shows up in the activity log as a warning. Use this sparingly — required gates exist to keep broken code out of PRs.

## Updates and logs

### Update download failed

Press `[u]` to retry. If it persists, fall back to `brew upgrade carlosdanieldev/tap/maestro --formula` or rebuild from source.

### Where do logs live?

Per-session logs are written by [`src/session/logger.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/logger.rs). View them with:

```bash
maestro logs --session <id>
```

Tracing-level diagnostics respect `RUST_LOG` (e.g. `RUST_LOG=maestro=debug maestro run --issue 42`).

## Permissions

### What's the difference between `permission_mode = "default"` and `"bypassPermissions"`?

- `"default"` — Claude prompts before destructive actions. Safe for first-time runs.
- `"acceptEdits"` — auto-accepts file edits but still prompts on commands.
- `"bypassPermissions"` — auto-accepts everything. Dangerous; only use in worktrees you're prepared to throw away.
- `"dontAsk"`, `"plan"`, `"auto"` — see the Claude Code documentation.

The setting lives under `[sessions]` in `maestro.toml`. The Maestro repo itself ships with `"bypassPermissions"` because every session runs in an isolated git worktree that contains the blast radius. **For your own projects, leave this at `"default"` unless you have equivalent isolation in place.** See [[Feature-Bypass-Review-Mode]] for the full risk model.

## Still stuck?

- Re-run `maestro doctor` and paste the output into a new issue.
- Include `maestro --version`, `claude --version`, and your OS / shell.
- Trim or attach the relevant `maestro logs --session <id>` output.
