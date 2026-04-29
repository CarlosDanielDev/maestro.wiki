# Completion Gates

## What it is

After a session reports completion, maestro runs a configurable list of shell commands inside the session's worktree before the result is accepted. Required gate failures move the session to `NEEDS_REVIEW` and block PR creation; optional gate failures emit a warning but allow the workflow to continue. Gates are the project's last automated checkpoint — they catch the "Claude said it was done but `cargo test` is red" class of regression before the work leaves the local environment.

The pipeline is defined in [src/gates/runner.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/gates/runner.rs), the gate types in [src/gates/types.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/gates/types.rs), and the orchestration around it lives in [src/tui/app/completion_pipeline.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/app/completion_pipeline.rs).

## When to use it

- You want every session to end with `cargo test` (or your project's equivalent) green before a PR is opened.
- You want lint, format, or build commands enforced uniformly across sessions and contributors.
- You want some checks to be advisory (run, log a warning, but don't block) and others to be hard fails.
- You want a bridge between `[[Feature-Sessions-and-Pool]]` reaching `RUNNING → GATES_RUNNING` and `[[Feature-PR-Review-Automation]]` only firing on green.

## How to use it

Add a `[sessions.completion_gates]` block to `maestro.toml`. Each gate has a `name`, a `run` command, and a `required` boolean:

```toml
[sessions.completion_gates]
enabled = true

[[sessions.completion_gates.commands]]
name = "fmt"
run = "cargo fmt --check"
required = true

[[sessions.completion_gates.commands]]
name = "clippy"
run = "cargo clippy -- -D warnings"
required = true

[[sessions.completion_gates.commands]]
name = "test"
run = "cargo test"
required = true
```

When a session transitions out of `RUNNING`, maestro builds the `Vec<CompletionGate>` from this config (or, if the new block is absent and the legacy `[gates]` block is enabled, falls back to a single `TestsPass` gate using `gates.test_command`). Each gate runs synchronously in the session's worktree directory; stderr is truncated for display in the activity log. Required failures transition the session to `NEEDS_REVIEW` and the PR is not created. Optional failures pass through with a warning entry in the activity log.

The gate runner is behind a `GateCheck` trait so tests can inject a mock — see [src/gates/runner.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/gates/runner.rs) for the trait and the production `GateRunner` impl.

Built-in gate kinds (in `CompletionGate`):

| Variant | Purpose |
|---------|---------|
| `TestsPass { command }` | Run a test command; exit 0 means pass. Used by the legacy `[gates]` block. |
| `FileExists { path }` | Verify a file exists in the worktree (e.g. `CHANGELOG.md`). |
| `FileContains { path, pattern }` | Verify a file matches a regex pattern. |
| `PrCreated` | Marker gate; verified externally once the PR is opened. |
| `Command { name, command, required }` | What `[[sessions.completion_gates.commands]]` entries become. |

## Configuration

See the `[sessions.completion_gates]` and `[gates]` sections of `[[Configuration-Reference]]`. Both can coexist in `maestro.toml`, but `[sessions.completion_gates]` takes precedence when its `enabled = true` and its `commands` array is non-empty.

## Caveats / known limits

- Gates run in the session's worktree, not the main repo. If your test command depends on shared state outside the tree (network services, generated files outside the repo), make that explicit in the gate command.
- A single gate can dominate session wall time — `cargo test` on a large crate can take minutes. Parallel sessions will each pay this cost in their own worktree; budget accordingly.
- The runner does not run gates concurrently for a single session; it walks the list in order. If one fails early, the remaining gates still run so you get a complete picture in the log.
- Required gate failures block PR creation but do **not** kill the session — `NEEDS_REVIEW` keeps the worktree intact for inspection.

## Related

- `[[Feature-Sessions-and-Pool]]`
- `[[Feature-PR-Review-Automation]]`
- `[[Feature-Doctor-and-Preflight]]`
- `[[Architecture]]`
- `[[Configuration-Reference]]`
