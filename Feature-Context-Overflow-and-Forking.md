# Context Overflow and Forking

## What it is

Long Claude sessions accumulate context until they bump against the model's window. Maestro watches each session's reported context percentage and, when it crosses a configurable threshold, automatically spawns a continuation session ("forks") with a structured handoff prompt summarising the parent's state. The fork inherits the parent's worktree and issue, so work continues without losing the thread.

Two crates collaborate: [src/session/context_monitor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/context_monitor.rs) tracks per-session context percentages and decides when to fire an overflow event, and [src/session/fork.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/fork.rs) builds the continuation `Session` and (optionally) compresses the handoff prompt via TurboQuant.

## When to use it

- You're running a long-form refactor or migration that won't fit in a single context.
- You want the safety of automatic continuation but bounded so a runaway loop doesn't fork indefinitely.
- You want to combine forking with `[[Feature-TurboQuant-Compression]]` to extend effective context further.

You probably don't need to think about it for short feature work — the threshold is high enough that small tasks finish well below it.

## How to use it

Forking is on by default. Tune it via `[sessions.context_overflow]` in `maestro.toml`:

```toml
[sessions.context_overflow]
overflow_threshold_pct = 70   # Fork when context usage hits 70 %
auto_fork = true              # Set false to merely warn instead of forking
commit_prompt_pct = 50        # Fire a "consider committing" hint at 50 %
max_fork_depth = 5            # Hard cap on chain depth — child of child of …
```

The key behaviours, all enforced in code:

- **`overflow_threshold_pct`**: when a session's reported context-usage fraction crosses this value, `ContextMonitor::check_overflow` returns a `ContextOverflowEvent`. The session must not have already triggered an overflow (the monitor records this in a `HashSet<Uuid>` so the event fires at most once per session).
- **`auto_fork`**: if `true`, the manager spawns a continuation session via `SessionForker::prepare_fork`. If `false`, the activity log records a warning and the operator decides what to do.
- **`commit_prompt_pct`**: a softer warning earlier in the curve — useful as a nudge to commit work-in-progress before the fork happens.
- **`max_fork_depth`**: `ForkPolicy` rejects forks that would push the chain past this depth, returning `ForkResult::Denied { reason }`. This prevents context-explosion loops.

The continuation prompt is rebuilt from session progress (recent stream events, commits, file changes). When TurboQuant is enabled, `ForkPolicy::with_turboquant` swaps in the compressed handoff so the child session starts with a smaller prompt — see `[[Feature-TurboQuant-Compression]]` for the compression details.

Forks appear in the activity log as `FORK ParentID → ChildID (reason: ContextOverflow 72%)` and in the dashboard as a new `SPAWNING → RUNNING` session with the same issue number.

## Configuration

See the `[sessions.context_overflow]` and `[turboquant]` sections of `[[Configuration-Reference]]`. The `fork_handoff_budget` token cap on `[turboquant]` controls how aggressively the handoff prompt is compressed.

## Caveats / known limits

- The threshold is a percentage of the per-model context window. The same setting at 70 % means 140k tokens on a 200k model and 70k tokens on a 100k model — adjust per your routed model in `[models.routing]`.
- A fork inherits the parent's worktree but starts a fresh Claude process — any in-memory state (open files, partial edits not yet saved to disk) is reconstructed from the handoff prompt only.
- `max_fork_depth = 5` is generous; reaching it usually signals a structural issue with the task (too large for any reasonable session pool). Treat denial as a hint to break the work into smaller issues.
- The monitor only sees what Claude reports back over `stream-json`; if a session bypasses normal reporting (custom CLI flags), context might not be tracked.

## Related

- `[[Feature-Sessions-and-Pool]]`
- `[[Feature-TurboQuant-Compression]]`
- `[[Architecture]]`
- `[[Configuration-Reference]]`
