# Getting Started

This guide takes you from a fresh install to a running agent session in roughly five minutes. It assumes you've followed [[Installation]] and that `maestro --version` prints something sensible. The examples below use the default Claude provider; switch with `--agent <id>` once you've configured another (see [[Multi-Agent Providers]]).

## 1. Initialize the config

From the root of the project you want Maestro to drive:

```bash
maestro init
```

This is **interactive** as of v0.24.0 — Maestro auto-detects your project's tech stack and your git remote, then prompts to confirm the provider (GitHub or Azure DevOps). Pass `--non-interactive` to take GitHub defaults without prompts (suitable for CI).

`init` writes a `maestro.toml` with sensible `build_command`, `test_command`, and `run_command` defaults. Detection covers Rust (`Cargo.toml`), Node (`package.json`), Python (`pyproject.toml` / `requirements.txt` / `setup.py`), and Go (`go.mod`). Polyglot repos have all detected stacks recorded under `languages`; the first one in canonical order (Rust → Node → Python → Go) drives the active command defaults.

If `maestro.toml` already exists and you've added new stack markers since (e.g. dropped a `package.json` next to your `Cargo.toml`):

```bash
maestro init --reset
```

`--reset` is **non-destructive**: it adds missing keys and updates auto-detected values, but never overwrites a key you've customized. The same flow is reachable in the TUI via **Settings → Project → Reset Settings (re-detect project stack)**.

## 2. Run preflight checks

```bash
maestro doctor
```

The doctor report covers:

- `gh installed` and `gh auth` — required for the default GitHub provider.
- `git installed`, `git user config`, `git remote` — required for worktree isolation and PR creation.
- `config exists` — checks `maestro.toml` is parseable.
- **Configured agent providers** — every enabled provider in `[agents]` is validated (CLI on `PATH` for subprocess providers; endpoint reachability + auth for HTTP providers). See [[Multi-Agent Providers]].
- `gh repo accessible` — confirms the configured repo is reachable.
- (When `[provider] kind = "azure_devops"`) `az cli` and `az identity` checks.

A `FAIL` on a required check blocks `maestro run`. Use `--skip-doctor` only when you've just verified the environment manually.

## 3. Your first session — prompt mode

```bash
maestro run --prompt "Explain what src/session/manager.rs does in one paragraph."
```

This launches a single agent session using the default provider (Claude unless you've changed `[agents].default`), parses its streaming output line-by-line, and renders progress in a ratatui TUI. Watch the activity log for tool calls; the right pane shows token spend in real time. When the session completes it transitions through `GATES_RUNNING` (running [[Completion Gates|Feature-Completion-Gates]]) and either `COMPLETED` or `NEEDS_REVIEW`.

Switch provider per session with `--agent`:

```bash
maestro run --agent ollama --prompt "Summarize the README in three bullets."
```

## 4. Your first session — issue mode

Label a GitHub issue `maestro:ready`, then:

```bash
maestro run --issue 42
```

Maestro fetches the issue body, sets `maestro:in-progress`, spawns a session in a fresh git worktree, and on success creates a PR with a cost report and transitions the label to `maestro:done`. Failed sessions land on `maestro:failed`.

To run a comma-separated batch:

```bash
maestro run --issue 42,43,44 --max-concurrent 3
```

## 5. The dashboard

Once a session is running you'll see:

- **Session panel** — per-session status (`QUEUED`, `RUNNING`, `GATES_RUNNING`, `COMPLETED`, etc.), elapsed time, cost, last tool call.
- **Activity log** — chronological feed of tool calls, status transitions, and gate results.
- **F-key bar** — `F1 Help`, `F2 Summary`, `F3 Full`, `F4 Costs`, `F5 Tokens`, `F6 Deps`, `F9 Pause`, `F10 Kill`, `Alt-X Exit`.
- **Cost strip** — total spend, agent count, elapsed time.

Full keyboard reference: [[Keyboard Shortcuts]].

## 6. One-shot vs continuous

For CI or scripting, use `--once` to skip the post-run summary overlay and exit immediately on completion:

```bash
maestro run --issue 42 --once
```

For walking through every ready issue in a milestone without manual prompts, use continuous mode:

```bash
maestro run --milestone "v1.0" --continuous
# or the short form:
maestro run --milestone "v1.0" -C
```

On a session failure the continuous run pauses with a `[s] skip / [r] retry / [q] quit` overlay. See [[Milestone Mode and Continuous|Feature-Milestone-Mode-and-Continuous]].

## 7. Cleaning up

- `q` from the dashboard quits Maestro and kills any running sessions.
- `maestro clean` prunes orphaned worktrees and lock files. Use `--dry-run` first to see what would be removed.

## Where to go next

- [[CLI Reference]] — every subcommand and flag.
- [[Configuration Reference]] — every `maestro.toml` key, organized by section.
- [[Architecture]] — the high-level data flow.
- [[Doctor and Preflight|Feature-Doctor-and-Preflight]] — what the checks actually do.
- [[Sessions and Pool|Feature-Sessions-and-Pool]] — the lifecycle in depth.
