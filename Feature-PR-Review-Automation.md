# PR Review Automation

## What it is

Automated PR review pipeline. When a session opens a pull request — or you point maestro at an existing PR — it spawns a Claude review session, parses the structured report into a typed list of concerns, posts it back as a PR comment, and surfaces each concern in the TUI so you can accept or reject the suggested change without context-switching to the GitHub UI.

The review-comment format is a fenced ``` ```json maestro-review ... ``` ``` block whose schema lives at [`docs/api-contracts/review-comment.json`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/api-contracts/review-comment.json). Any reviewer (Claude, a council role, or — eventually — another LLM) emits the same schema, so the TUI's parsing path is single-source.

## When to use it

- A maestro session just opened a PR and you want a structured review pass before you merge.
- An external PR landed and you want a triaged checklist instead of hand-reading the diff.
- You are running a multi-reviewer "council" pattern and want each reviewer's concerns rendered side-by-side.

## How to use it

Two entry points:

1. **In-session slash command** — inside a Claude session, type `/review <pr-number>`. It is parsed by [`SlashCommand::Review`](https://github.com/CarlosDanielDev/maestro/blob/main/src/commands/slash.rs) and dispatched to the review pipeline.
2. **Auto-review on PR creation** — when a session transitions to `NEEDS_PR` and a PR is opened, [`run_review_cycle`](https://github.com/CarlosDanielDev/maestro/blob/main/src/review/auto_review.rs) is called automatically: it spawns the configured agent provider with `"/review <pr>"`, parses the response, posts the rendered comment with `gh pr comment`, and returns the parsed report to the TUI. With the default Claude provider this runs `claude --print "/review <pr>"`; other providers use their own transport.

The PR Review screen (open from the home screen with `R`) shows a list of pending PRs, the selected PR's diff in the right pane, and the parsed concerns with severity badges (`critical` / `warning` / `suggestion`). Per-concern keys:

| Key | Action |
| --- | --- |
| `j` / `k` | Move between concerns |
| `Enter` | Open the diff view at the cited file/line |
| `a` | Accept and apply the suggested change |
| `r` | Reject (records `ConcernStatus::Rejected`) |
| `s` | Skip for later |
| `Esc` | Back to PR list |

Accepted suggestions go through [`apply.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/review/apply.rs) and `git_apply.rs` to translate the structured fix into a real git change. Every accept / reject / skip is recorded in the audit log via [`AuditLogger`](https://github.com/CarlosDanielDev/maestro/blob/main/src/review/audit.rs) — there is no "silent" mutation.

## Configuration

`[review]` controls whether the cycle runs and which command is used (default `gh pr review {pr_number} --comment --body 'Automated review by Maestro'`). `[review.reviewers]` is the optional list of multi-reviewer "council" roles. See [[Configuration Reference]] for the full shape.

The review cycle tolerates a network drop on the comment-post step — the report still shows up in the TUI even if `gh pr comment` failed, and a warning is logged via `tracing`.

## Caveats / known limits

- The review pipeline shells out to the configured agent provider (Claude by default; see [[Multi-Agent Providers]]). If the provider is unavailable (CLI missing for subprocess providers, endpoint unreachable for HTTP providers) the report is empty rather than absent, so the TUI shows "no concerns" — this is intentional so the rest of the pipeline keeps working.
- Only the v1 schema is recognised. Older fenced JSON blocks parse to an empty report.
- Accepting a concern applies the fix in a git working directory; auto-accept across the entire report is the [[Feature Bypass Review Mode|Feature-Bypass-Review-Mode]] surface and carries safety implications.
- Council roles are sequential, not parallel — a multi-reviewer pass is N times the wall-clock cost.

## Related

- [[Feature Bypass Review Mode|Feature-Bypass-Review-Mode]] — auto-accept all suggestions without confirmation.
- [[Architecture]] — how review fits in the session-completion pipeline.
- [[CLI Reference]] — `/review` is exposed in-session, not as a top-level subcommand.
- [[Configuration Reference]] — `[review]`, `[review.reviewers]`.
