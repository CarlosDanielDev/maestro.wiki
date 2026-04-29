# Milestone Mode and Continuous Work

## What it is

Two related batch modes for working through more than one issue at a time:

- **Milestone mode** runs every `maestro:ready` issue in a named milestone in dependency order, respecting the level graph encoded in the milestone description and the `Blocked By` section of each issue.
- **Continuous mode** (`--continuous` / `-C`) auto-advances to the next ready issue after each session completes. On failure it pauses with a `[s] skip / [r] retry / [q] quit` overlay so a human can decide before the run keeps moving.

Together they cover unattended runs ("ship the entire 0.17.0 milestone overnight") and supervised runs ("walk me through the milestone, but stop on every failure").

## When to use it

- You have a milestone with issues that respect a dependency graph and want them shipped in order.
- You want unattended progress through a queue without re-running the CLI for every issue.
- You want a clear audit trail of what completed, what skipped, and what failed across a multi-hour run.

## How to use it

Run a milestone in batch mode, sequentially:

```bash
maestro run --milestone "v0.17.0" --continuous
```

Run a milestone in parallel, capped at the pool size:

```bash
maestro run --milestone "v0.17.0" --max-concurrent 3
```

In continuous mode the dashboard status bar shows `current issue` / `completed` / `skipped` counters tied to the `ContinuousModeState` ([continuous.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/continuous.rs)). When a session fails, the loop pauses and the overlay surfaces:

| Key | Action |
| --- | --- |
| `s` | Skip the failed issue — it is recorded in the failure list and the run advances |
| `r` | Retry the failed issue from a fresh session |
| `q` | Quit the continuous run; partial results stay in the dashboard |

You can also browse milestones interactively. From the home screen press `M` to open the milestone overview, which shows real-time completion gauges over `open_issues / closed_issues`. Inside a milestone:

| Key | Action |
| --- | --- |
| `j` / `k` | Move between milestones / issues |
| `Tab` | Switch the right pane between issue list and markdown preview |
| `Enter` | Drill into the focused issue |
| `r` | Run all open issues in the focused milestone |
| `Esc` | Back |

## Configuration

`[provider]` (and the legacy `[github]`) control which labels mark issues as ready for the run. `max_concurrent` and the rest of `[sessions]` cap parallelism. See [[Configuration Reference]].

For the dependency graph format used inside the milestone description (the `## Dependency Graph (Implementation Order)` section with Level N rows and the `Sequence:` line), see [[Contributing]] — every milestone must declare it.

## Caveats / known limits

- Continuous mode pauses on the first failure even when later issues are independent of it. This is intentional — review and decide before drifting further.
- Skipped issues stay in the failure list; they are not retried automatically. Re-run them with `maestro add <issue>` afterwards.
- Issues without `Blocked By: - None` (or a parseable `#NNN` reference) are treated as Level 0; malformed sections do not block the run but are noisy in the logs.
- The milestone overview `r` runs every *open* issue in the milestone — including issues without `maestro:ready`. Filter labels in [[Feature Issue Browser|Feature-Issue-Browser]] if you want stricter selection.

## Related

- [[Feature Sessions and Pool|Feature-Sessions-and-Pool]] — the underlying pool that runs each issue.
- [[Feature Issue Browser|Feature-Issue-Browser]] — when you want a curated subset rather than the whole milestone.
- [[Feature Issue and Milestone Wizards|Feature-Issue-and-Milestone-Wizards]] — for *building* the milestone you intend to run.
- [[Configuration Reference]] — `[sessions]`, `[provider]`, `[github]`.
