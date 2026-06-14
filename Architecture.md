# Architecture

This page is a layer-by-layer tour of how Maestro is built. It is grounded in the source tree at v0.28.0+ and links every layer back to the modules that implement it. For configuration knobs, see [[Configuration Reference]]. For dev workflow, see [[Contributing]]. For the multi-agent runtime (subprocess vs HTTP transports), see [[Multi-Agent Providers]]; for the orchestration layer, see [[Team Orchestration]].

## High-level system

```mermaid
flowchart TB
    User([User]) -->|invokes| CLI[clap CLI<br/>src/cli.rs<br/>src/main.rs]
    CLI -->|dispatches| CMDS[Subcommands<br/>src/commands/]
    CMDS -->|dashboard / run| TUI[ratatui TUI<br/>src/tui/]
    CMDS -->|run / queue / continuous| Pool[Session Pool<br/>src/session/pool.rs]
    Pool -->|spawn| WT[Worktree<br/>src/session/worktree.rs]
    Pool -->|spawn| Claude[claude CLI subprocess<br/>--output-format stream-json]
    Claude -->|stdout| Parser[Stream Parser<br/>src/session/parser.rs]
    Parser -->|StreamEvent| Mgr[Session Manager<br/>src/session/manager.rs]
    Mgr -->|state mutations| Store[State Store<br/>src/state/store.rs]
    Store -->|atomic JSON| State[(maestro-state.json)]
    Mgr -->|on Completed| Gates[Completion Gates<br/>src/gates/]
    Gates -->|all required pass| PR[PR Creator<br/>src/provider/github/pr.rs]
    PR -->|gh / az CLI| Provider[Provider abstraction<br/>src/provider/]
    Provider -->|GitHub| GH[(github.com)]
    Provider -->|Azure DevOps| AZ[(dev.azure.com)]
    TUI <-->|reads / renders| Pool
    TUI <-->|reads / renders| Store
    Mgr -->|context overflow| Fork[Forker<br/>src/session/fork.rs]
    Fork --> Pool
    TQ[TurboQuant pipeline<br/>src/turboquant/] -.->|optional compression| Pool
    Updater[Self-Upgrade<br/>src/updater/] -.->|on demand| CLI
```

## CLI entry and command dispatch

`maestro` starts at [`src/main.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/main.rs) — a `#[tokio::main]` async entry point. It parses the top-level command line with `clap` (derive macros, see [`src/cli.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs)) and routes to one of the subcommand handlers under [`src/commands/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/commands). The subcommand surface is enumerated by [[CLI Reference]]. The crate root is small ([`src/lib.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/lib.rs)) and only declares public modules — most logic lives in feature directories.

A few subcommands (`run`, `dashboard`, `resume`) raise the ratatui TUI; the rest are headless (e.g. `doctor`, `clean`, `logs`, `init`).

## Session pool and worktrees

The session pool ([`src/session/pool.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/pool.rs)) is the scheduler. It enforces a configurable cap on concurrent sessions, promotes queued sessions when slots free up, and respects the dependency graph drawn from `blocked-by:#N` labels and body references.

Each promotion creates a new git worktree via [`GitWorktreeManager`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/worktree.rs) so two sessions can never write to the same checkout. The pool then spawns the configured agent provider as a child process (the `claude` CLI by default, or Codex/Qwen/OpenCode; Ollama and MiniMax stream over HTTP instead) and pipes its streamed output into the parser.

The pool also exposes lifecycle hooks (`pause_all`, `resume_all`, `on_session_completed`) consumed by both the TUI key handlers and the headless `--once` / `--continuous` modes.

Cross-cutting modules that the pool composes with:

- [`src/session/manager.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/manager.rs) — `ManagedSession` wraps the child process handle, owns the SIGSTOP/SIGCONT pause primitives, and routes `StreamEvent`s into session state.
- [`src/session/context_monitor.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/context_monitor.rs) — watches each session's context-window usage; triggers a fork when usage crosses the configured threshold (see [[Feature-Context-Overflow-and-Forking]]).
- [`src/session/fork.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/fork.rs) — builds a continuation prompt for the next session in a fork chain.
- [`src/session/retry.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/retry.rs) — intent-aware retry policy for "hollow" responses (no edits, no useful output).
- [`src/session/cleanup.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/cleanup.rs) — prunes orphaned worktrees on `maestro clean`.

## Stream parser

The Claude CLI emits one JSON object per line. [`parse_stream_line`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/parser.rs) reads each line, classifies it into a typed `StreamEvent` ([`src/session/types.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/types.rs)), and forwards it to the manager. Recognised event shapes include `assistant` text, `assistant` tool-use, `tool_result`, `result` (which carries `cost_usd`, `duration_ms`, `session_id`, and final token usage), and `error`.

Parsing is line-by-line and decoupled from rendering: events flow into the state store, and the TUI re-reads state on every tick. This decoupling is what lets the TUI stay responsive while sessions run, and what lets `--once` / CI usage skip the TUI entirely.

## Session lifecycle (state machine)

The canonical state machine lives in [`SessionStatus`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/types.rs). There are 14 states; transitions are validated by `SessionStatus::valid_transitions`, and any attempted illegal transition is rejected at runtime.

```mermaid
stateDiagram-v2
    [*] --> Queued: enqueue
    Queued --> Spawning: pool slot free
    Queued --> CiFix: CI failed (auto-fix)
    Queued --> ConflictFix: merge conflict detected
    Queued --> Killed: cancelled
    Spawning --> Running: process spawned
    Spawning --> Errored: spawn failed
    Spawning --> Killed: cancelled
    Running --> Paused: SIGSTOP
    Running --> Stalled: idle timeout
    Running --> GatesRunning: stream Completed
    Running --> NeedsPr: needs PR creation
    Running --> CiFix: CI failure escalated
    Running --> ConflictFix: conflict escalated
    Running --> Errored: subprocess failed
    Running --> Killed: SIGTERM
    Running --> Completed: direct (no gates)
    Paused --> Running: SIGCONT
    Paused --> Killed: cancelled
    Stalled --> Retrying: auto-retry
    Stalled --> Killed: cancelled
    Stalled --> Errored: retries exhausted
    GatesRunning --> Completed: all required gates pass
    GatesRunning --> NeedsReview: required gate failed
    GatesRunning --> Errored: gate runner crashed
    Retrying --> Spawning: re-attempt
    Retrying --> Errored
    Retrying --> Killed
    CiFix --> Spawning: spawn fix session
    CiFix --> Errored
    CiFix --> Killed
    NeedsPr --> Completed: PR created
    NeedsPr --> Errored: PR creation failed
    ConflictFix --> Spawning: spawn conflict-fix session
    ConflictFix --> Errored
    ConflictFix --> Killed
    Errored --> Retrying: re-attempt
    Completed --> [*]
    NeedsReview --> [*]
    Killed --> [*]
```

Terminal states (`Completed`, `NeedsReview`, `Killed`) have no outgoing transitions. `Errored` is terminal-by-default but exposes a single edge into `Retrying` so the operator (or `auto_retry` config) can re-attempt without rebuilding the session record.

## State persistence

[`StateStore`](https://github.com/CarlosDanielDev/maestro/blob/main/src/state/store.rs) writes `maestro-state.json` atomically: it acquires an exclusive POSIX lock on a sibling `.lock` file, serialises the state to `*.json.tmp`, and renames it over the live file. Reads take a shared lock. The result is that concurrent saves cannot corrupt the file and a crashed write leaves the previous state intact. `MaestroState` carries the session list, total cost, file-claim map, and a `last_updated` timestamp.

Backwards compatibility is intentional: the loader tolerates legacy JSON missing newer fields (e.g. TurboQuant handoff token counts), so upgrading the binary doesn't invalidate existing state files.

## File-claim system

[`FileClaimManager`](https://github.com/CarlosDanielDev/maestro/blob/main/src/state/file_claims.rs) is a process-internal registry that gates which session may write a given file. When a session declares its planned edits, the manager either grants or rejects each claim and records conflicts for later inspection. The manager also synthesises a per-session system prompt fragment listing the files that session owns — this is appended to the Claude system prompt so the model sees its allowed scope.

## Completion gates

After a session reaches `GatesRunning`, the [`GateRunner`](https://github.com/CarlosDanielDev/maestro/blob/main/src/gates/runner.rs) executes the configured gate commands (defaults: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`; user-extensible via `[[sessions.completion_gates.commands]]` — see [[Feature-Completion-Gates]] and [[Configuration Reference]]). Each gate returns a `GateResult`; the helpers `all_gates_passed` and `all_required_gates_passed` decide whether the session advances to `Completed` or `NeedsReview`.

## Provider abstraction

Maestro supports both GitHub (via `gh` CLI) and Azure DevOps (via `az` CLI). The contract is the [`GitHubClient`](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/github/client.rs) trait — `Send + Sync` so it can be shared across tasks. Two implementations live under [`src/provider/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider): a `gh`-backed client in `provider/github/` and an `az`-backed client in `provider/azure_devops/`. `create_provider` ([`provider/mod.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/mod.rs)) builds the right one from `[provider]` config; `detect_provider_from_remote` infers the kind from the git remote URL when the user hasn't set one explicitly.

PR creation, CI polling, label transitions, and merging all flow through this trait so adding a new forge means implementing one trait, not editing call sites scattered across the codebase. See [[Feature-Multi-Provider-GitHub-Azure]].

## TUI architecture

The TUI is built on [`ratatui`](https://github.com/ratatui-org/ratatui) in immediate-mode: every frame, the event loop in [`src/tui/app/mod.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/app/mod.rs) polls for crossterm events, advances state, and re-draws everything from scratch. The `App` struct owns one `NavigationStack` plus an `Option<...Screen>` for each top-level surface (Home, Issue Browser, Milestone, Settings, PR Review, Sanitize, Adapt, PRD, Roadmap, etc.).

Two layers of structure keep this manageable:

- **Screens** ([`src/tui/screens/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens)) — top-level surfaces such as the issue browser, milestone wizard, or settings. Each owns its own state and key handler.
- **Widgets** ([`src/tui/widgets/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/widgets)) — reusable rendering primitives (gauges, dependency graph, marquee, F-key bar, spinner, etc.).

Concerns that don't fit into a single screen are split into `app/*.rs` modules: `event_handler.rs`, `data_handler.rs`, `session_lifecycle.rs`, `completion_pipeline.rs`, `pr_retry.rs`, `ci_polling.rs`, `context_overflow.rs`, `bypass.rs`, and so on. Splitting by concern keeps each file under the project's 400-line guideline (see [`scripts/check-file-size.sh`](https://github.com/CarlosDanielDev/maestro/blob/main/scripts/check-file-size.sh)).

## Self-upgrade subsystem

[`src/updater/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater) runs an async version check at startup. When a newer release is detected, the operator can press `[u]` to download and install it. The installer ([`updater/installer.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater/installer.rs)) verifies the download against a trusted host list (`is_trusted_download_url`), takes a backup, and uses `replace.rs` to swap the binary atomically. A re-launch lock (`lock.rs`) prevents two upgrade flows from racing.

## TurboQuant pipeline

[TurboQuant](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/mod.rs) is an experimental context compression pipeline. Two algorithms compose:

- [`polar.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/polar.rs) — **PolarQuant** encodes a vector's direction with recursive polar-angle quantisation at `total_bits − 1` bits.
- [`qjl.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/qjl.rs) — **QJL** (Johnson–Lindenstrauss) sketches the residual using a seeded random projection.

[`adapter.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/adapter.rs) bridges the math into the session lifecycle: when active, `MaestroState::compact` collapses bursty activity-log entries into a single quantised summary, shrinking the state file and any future fork-handoff prompt. [`budget.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/budget.rs) caps how many tokens the compressed handoff is allowed to consume. Runtime toggle is `Ctrl+q`. See [[Feature-TurboQuant-Compression]].

## Key design decisions

**Shell out to `gh` / `az` instead of speaking REST.** Maestro reuses the user's existing CLI auth and inherits free retries, pagination, and rate-limit behaviour. The trade-off is a process-spawn per call; in practice the cost is dwarfed by Claude inference, and the simplicity buys disproportionate maintainability.

**One worktree per session.** Disk space is cheap; correctness is not. With every session in its own worktree, a parallel write conflict becomes impossible at the filesystem layer, and the file-claim map only has to arbitrate logical (semantic) overlap.

**Stream-json parsed line-by-line, state mutated ahead of render.** The parser, state store, and TUI never share a lock. The TUI re-reads state on every tick and the parser writes through the manager — the result is that a slow render never blocks a session, and a stalled subprocess never freezes the dashboard.
