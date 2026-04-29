# Sessions and the Session Pool

## What it is

A *session* is one Claude Code subprocess working on a unit of input — a free-form prompt, a single GitHub issue, or one slot in a milestone batch. The *session pool* is the bounded queue + scheduler that fans out N sessions in parallel, each isolated in its own git worktree, and aggregates their output into a single dashboard.

## When to use it

- You want to grind through several `maestro:ready`-labelled issues in parallel.
- You want to see, pause, and kill long-running Claude sessions from one place.
- You want each session sandboxed so two agents never edit the same file at the same time.
- You want session history and per-run cost preserved across crashes.

## How to use it

Spawn a single ad-hoc session:

```bash
maestro run --prompt "Refactor src/foo.rs to remove the static mutables"
```

Spawn one session per issue (comma-separated):

```bash
maestro run --issue 412,415,418
```

Spawn every open issue in a milestone:

```bash
maestro run --milestone "v0.17.0"
```

Cap parallelism for this run only:

```bash
maestro run --milestone "v0.17.0" --max-concurrent 2
```

In the TUI, every session shows a status badge — `QUEUED`, `SPAWNING`, `RUNNING`, `GATES_RUNNING`, `COMPLETED`, `NEEDS_REVIEW`, `ERRORED`, `PAUSED`, `KILLED`, `STALLED`, `RETRYING`, `CI_FIX`, `NEEDS_PR`, or `CONFLICT_FIX`. The valid transitions are encoded in [`SessionStatus::valid_transitions`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/types.rs); illegal transitions are rejected and logged.

Per-session keys (focused panel): `p` pauses (SIGSTOP), `r` resumes (SIGCONT), `k` kills (SIGTERM), `Enter` opens the detail view, `l` opens the activity log.

Pool-level state lives in [`SessionPool`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/pool.rs). Each accepted session goes through the [`ManagedSession`](https://github.com/CarlosDanielDev/maestro/blob/main/src/session/manager.rs) lifecycle: worktree allocation → subprocess spawn → stream-json parsing → gate run → completion / PR creation.

## Configuration

The pool reads its limits from `[sessions]` and the gates pipeline from `[sessions.completion_gates]`. See [[Configuration Reference]] — the relevant sections are `[sessions]`, `[sessions.hollow_retry]`, `[sessions.context_overflow]`, `[sessions.conflict]`, and `[sessions.completion_gates]`.

Key knobs:

- `max_concurrent` — how many sessions can be `RUNNING` at the same time.
- `stall_timeout_secs` — silence-detector before a session transitions to `STALLED` and is eligible for `RETRYING`.
- `permission_mode` — `default` prompts, `acceptEdits` accepts file edits, `bypassPermissions` accepts everything (see [[Feature Bypass Review Mode|Feature-Bypass-Review-Mode]]).
- `max_retries` and `retry_cooldown_secs` — control the `Errored → Retrying → Spawning` loop.

## Caveats / known limits

- Each session takes a full git worktree. Disk pressure is real on large repos with `max_concurrent` above 4-6.
- The pool serialises file edits via the [`FileClaimManager`](https://github.com/CarlosDanielDev/maestro/blob/main/src/state/file_claims.rs); a session that can't acquire a claim waits rather than racing.
- `Completed` and `NeedsReview` are terminal — there is no transition back. Re-run from a fresh session if you need to redo the work.
- `Killed` releases its worktree but leaves any commits the agent already pushed; clean up branches manually if needed.

## Related

- [[Architecture]] — full system diagram including the pool's place in the pipeline.
- [[Feature TUI Dashboard|Feature-TUI-Dashboard]] — what each pane around the pool actually shows.
- [[Feature Completion Gates|Feature-Completion-Gates]] — what runs after a session reaches `Completed`.
- [[Feature Context Overflow and Forking|Feature-Context-Overflow-and-Forking]] — how long sessions transition into continuation sessions.
- [[Configuration Reference]] — every knob mentioned above.
