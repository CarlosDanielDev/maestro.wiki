# Home and Landing Screens

## What it is

Launching `maestro` with no subcommand opens an idle dashboard with a quick-actions menu, contextual work suggestions, recent-session history, and a project-stats banner. It is the friendliest entry point — no configuration read errors, no spawned processes — and the place you return to between session runs. The screen is implemented in [src/tui/screens/home/](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/home/) with a separate [landing/](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/landing/) screen that handles the very first launch (pre-config or freshly-cloned repo).

## When to use it

- You ran `maestro` with no flags (default invocation) and want a place to choose what to do next.
- You finished a session and want to see suggestions for the next piece of work without typing a command.
- You want to glance at repo/branch identity, milestone progress, or a recent-activity readout before diving in.
- You want to launch any major flow (Issue Browser, Milestone Overview, Prompt Input, Cost Dashboard, Settings, Self-Upgrade) with a single keypress.

The Landing screen takes over instead when no `maestro.toml` is detected — its only job is to point you at `[[Feature-Doctor-and-Preflight]]` or `maestro init`.

## How to use it

Launch `maestro` from any repo and the home screen appears. Quick actions are listed on the left pane and each is bound to a single key:

| Key | Action |
|-----|--------|
| `i` | Browse Issues — open `[[Feature-Issue-Browser]]` |
| `m` | Browse Milestones — open the milestone overview |
| `M` (shift+m) | Review Milestone — open `[[Feature-Milestone-Health-Review]]` |
| `r` | Run Prompt — open the freeform prompt input |
| `a` | Adapt Project — launch `[[Feature-Adapt-Pipeline]]` wizard |
| `p` | Review PRs — open `[[Feature-PR-Review-Automation]]` |
| `s` | Status — jump to the active sessions overview |
| `c` | Cost Report — open `[[Feature-Cost-and-Token-Dashboards]]` |
| `t` | Token Report — token-level dashboard |
| `Q` (shift+q) | TurboQuant Savings — see `[[Feature-TurboQuant-Compression]]` |
| `S` (shift+s) | Settings — open `[[Feature-Settings-Screen]]` |
| `u` | Update Maestro — see `[[Feature-Self-Upgrade]]` |
| `q` | Quit — confirm-exit overlay |

Navigate with `j`/`k` or arrow keys; press `Tab` to move focus between the quick-actions pane and the suggestions pane. The suggestions panel auto-refreshes when you return from a completed session and can be force-refreshed with `R`. While a refresh is running, a small spinner is shown — the screen is responsive but the suggestions list is stale until it lands.

The full quick-action table is defined as a single compile-time array in [src/tui/screens/home/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/home/mod.rs); the indices, labels, and dispatched modes cannot drift because the table is the only source of truth.

## Configuration

Home and landing have very little user-tunable configuration. Mascot rendering on the home screen is controlled by `[tui]`:

```toml
[tui]
show_mascot = true       # turn the mascot on/off
mascot_style = "default" # see [[Feature-Mascot]] for the available styles
```

See `[[Configuration-Reference]]` for the full `[tui]` section.

## Caveats / known limits

- Suggestions are generated locally from your repo state; they do not call out to any cloud service. If you have no open issues, the panel is empty by design.
- The marquee on the project-stats bar can feel busy on narrow terminals — the marquee logic in `home/mod.rs` resets the scroll whenever the repo, branch, username, or milestone changes underneath it, but the easy fix is to make the terminal a few columns wider.
- The Landing screen is intentionally minimal. It will not let you spawn sessions; finish `maestro init` first.

## Related

- `[[Feature-Issue-Browser]]`
- `[[Feature-Milestone-Mode-and-Continuous]]`
- `[[Feature-Settings-Screen]]`
- `[[Feature-Doctor-and-Preflight]]`
- `[[Feature-Self-Upgrade]]`
- `[[Keyboard-Shortcuts]]`
