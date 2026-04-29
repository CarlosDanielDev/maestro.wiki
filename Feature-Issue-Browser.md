# Issue Browser

## What it is

The issue browser is a TUI screen that lists open GitHub issues for the active repo, lets you filter and select them, and launches one or many sessions in a single confirmation step. It replaces the older flow of remembering issue numbers and typing them into `maestro run --issue …`.

## When to use it

- You are about to start work and want to see what's `maestro:ready` without leaving the terminal.
- You want to launch several issues at once — separately or as a single unified session that produces one PR.
- You want to filter by free-text or by milestone before launching.

## How to use it

From the dashboard or home screen, press `i` to open the issue browser. Issues are fetched via the active provider (`gh` for GitHub, `az` for Azure DevOps) and decorated with their labels.

Navigation:

| Key | Action |
| --- | --- |
| `j` / `k` or arrows | Move selection |
| `Space` | Toggle multi-select on the focused issue |
| `Enter` | Launch the selected issue(s) |
| `/` | Filter by free-text (title, number, labels) |
| `m` | Filter by milestone |
| `c` | Clear all filters |
| `r` | Refresh from GitHub |
| `Esc` | Back to the previous screen |

When you press `Enter` with one or more issues selected, an inline prompt overlay appears (see [`IssuePromptOverlay`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/issue_browser/mod.rs)). You can:

- Type an extra prompt to prepend to the issue body — useful for short instructions like "skip the test stub, just write the implementation."
- Press `Enter` again to launch with an empty prompt (issue body becomes the entire prompt).
- For multi-select, press `Ctrl-U` to toggle **Unified PR** mode: one session works through all selected issues on one branch and opens a single PR. Off (the default) launches one session per issue, one PR per issue (the **one-PR-per-issue** convention this project follows).

Each launched session goes through the standard pipeline: worktree allocation, label transition (`maestro:ready → in-progress`), Claude subprocess, completion gates, PR creation. See [[Feature Sessions and Pool|Feature-Sessions-and-Pool]].

## Configuration

`[github]` / `[provider]` `issue_filter_labels` controls which issues are listed by default — usually `["maestro:ready"]`. To see all open issues, clear the filter inside the screen with `c` or remove the label from your config. See [[Configuration Reference]].

## Caveats / known limits

- The list is a snapshot from the moment you opened it; press `r` to refresh after changing labels on github.com.
- Unified PR mode reuses one branch — that is the *only* time PRs are bundled; the project convention is otherwise one PR per issue (see [[Contributing]]).
- The filter is a substring match, not regex. Numbers are matched as substrings of the printed `#NNN`.
- Free-text input is capped at 2048 characters in the prompt overlay.

## Related

- [[Feature Issue and Milestone Wizards|Feature-Issue-and-Milestone-Wizards]] — when you want to *create* an issue rather than launch one.
- [[Feature Milestone Mode and Continuous|Feature-Milestone-Mode-and-Continuous]] — for whole-milestone batches.
- [[Keyboard Shortcuts]] — every key on this screen and others.
- [[Configuration Reference]] — `[github]`, `[provider]`, `issue_filter_labels`.
