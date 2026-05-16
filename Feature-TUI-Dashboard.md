# TUI Dashboard

## What it is

The TUI dashboard is the always-on terminal view that maestro presents while sessions are running. It is built with [ratatui](https://ratatui.rs) on top of [crossterm](https://crates.io/crates/crossterm), and renders in immediate-mode 60 times a second. Every panel reads from the same shared `App` state — there is no per-panel cache to keep in sync.

**Agent graph view** is default-on as of v0.26.0 (#710) — `views.agent_graph_enabled = true` is the default, and a startup migration backfills the key into older `maestro.toml` files automatically. Press `[g]` to toggle between the agent-graph view and the legacy panel layout at runtime. The graph shows sessions as nodes with role-colored sprites (Orchestrator/Reviewer/Docs), animated pulses during subagent dispatches, and connected file nodes for active edits. See [[Migration Notes]] for the migration.

## When to use it

- You launched `maestro run` (or any subcommand that promotes to dashboard mode) and want to watch the work.
- You need to pause, kill, or retry a session without leaving the terminal.
- You want a live cost gauge so you can stop a runaway session early.

## How to use it

Start it implicitly with any session-launching command:

```bash
maestro run --milestone "v0.17.0"
```

The screen is divided into three vertical strips:

1. **Session grid** — one cell per session. Cell layout is computed by [`GridLayout::calculate`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/panels.rs); maestro picks the rows × cols that maximise visible-area-per-session. Each cell shows the status badge, model, elapsed time, current cost, and the most recent activity line.
2. **Activity log** — global feed of what every session is doing right now ([`activity_log.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/activity_log.rs)). Tool calls render with parameters: `Edit src/foo.rs`, `$ cargo test`, `Thinking...` while a thinking block is open, then `Thought for 4s` when it closes. Plain text chunks are deliberately suppressed to keep the log readable.
3. **F-key bar** — fixed footer with the global mode/cost strip on the left and the F1-F10 + `Alt-X` legend on the right. The F-key badges use the amber-on-black DOS-style theme; colors are configurable via `[tui.theme.overrides] fkey_badge_bg / fkey_badge_fg`.

Entry-point keys (always on):

| Key | Action |
| --- | --- |
| `j` / `k` or arrows | Move focus between session cells |
| `Enter` | Open the focused session's detail view |
| `F1` | Help screen |
| `F2` | Per-session summary overlay |
| `F3` | Fullscreen the focused cell |
| `F4` | Cost dashboard ([[Feature Cost and Token Dashboards\|Feature-Cost-and-Token-Dashboards]]) |
| `F5` | Token dashboard |
| `F6` | Dependency graph |
| `F9` | Pause / resume the focused session |
| `F10` | Kill the focused session |
| `Alt-X` | Exit maestro |

A full list — including every contextual screen (issue browser, milestone overview, prompt input, settings, etc.) — lives on [[Keyboard Shortcuts]].

## Configuration

`[tui]`, `[tui.theme]`, and `[tui.layout]` in [[Configuration Reference]] control rendering: ASCII vs Nerd Font icons, mascot visibility, dashboard density, the activity-log height, and theme presets / overrides.

## Caveats / known limits

- Below ~80 columns the grid collapses to a single column and the activity log pinches; resize the terminal or press `F3` to focus one session.
- The amber F-key badges assume a dark terminal background. Switch `[tui.theme] preset = "light"` if the colors invert poorly.
- The activity log is in-memory only — exit the dashboard and the log is gone. Use `maestro logs --session <id>` for the persisted per-session transcript.

## Related

- [[Keyboard Shortcuts]] — every key, grouped by screen.
- [[Feature Sessions and Pool|Feature-Sessions-and-Pool]] — the data model behind each cell.
- [[Feature Cost and Token Dashboards|Feature-Cost-and-Token-Dashboards]] — the F4 / F5 deep dives.
- [[Architecture]] — how the TUI fits with the session pool and state store.
