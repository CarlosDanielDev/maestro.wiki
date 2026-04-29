# Feature: Settings Screen

## What it is

The **Settings screen** is a tabbed in-TUI editor for almost every value in `maestro.toml`. It exposes 12 tabs — Project, Sessions, Budget, GitHub, Notifications, Gates, Review, Theme, Layout, Flags, TurboQuant, and Advanced — each populated with `Toggle`, `NumberStepper`, `TextInput`, `Dropdown`, and `ListEditor` widgets backed by per-field validators. The screen also surfaces the Caveman-Mode toggle, which lives in `.claude/settings.json` rather than `maestro.toml`.

Source: [`src/tui/screens/settings/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/settings/mod.rs) (`mod.rs` is the screen entry; `validation.rs` holds the per-field validators; `caveman_row.rs` handles the `.claude/settings.json` toggle row).

## When to use it

- You want to flip a toggle (e.g. enable TurboQuant, change theme preset, raise the budget cap) without leaving the TUI.
- You want immediate validation feedback as you type — the screen surfaces validation severities (Error, Warning) per field.
- You're onboarding and want a visual guide to what each setting does, with sensible defaults already populated.

## How to use it

**Open the screen** from the dashboard with the Settings shortcut (see [[Keyboard-Shortcuts]]).

**Navigate** between tabs with left/right arrows or Tab/Shift-Tab. Within a tab, up/down moves between fields; Enter activates the focused widget; Esc backs out.

**Tab inventory** ([`SettingsTab::ALL`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/settings/mod.rs)):

| Tab | What it edits |
|-----|---------------|
| Project | `[project]` — repo, base_branch, language, build/test/run commands |
| Sessions | `[sessions]` — concurrency, timeouts, model, mode, retries |
| Budget | `[budget]` — per-session cap, total cap, alert threshold |
| GitHub | `[github]` — issue filter labels, auto-PR, auto-merge, cache TTL |
| Notifications | `[notifications]` — desktop, Slack, webhook URL, rate limit |
| Gates | `[gates]` — completion gates and CI auto-fix |
| Review | `[review]` — review automation enable/command/reviewers |
| Theme | `[tui.theme]` — preset and per-color overrides |
| Layout | `[tui.layout]` — orientation, density, preview ratio |
| Flags | `[flags]` — feature flag toggles |
| TurboQuant | `[turboquant]` — enable, bit width, strategy, budgets |
| Advanced | Concurrency, monitoring, plugin/mode display, Caveman Mode |

**Caveman Mode toggle** sits in the Advanced tab and edits `.claude/settings.json` rather than `maestro.toml`. See [`src/settings/claude_settings.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/settings/claude_settings.rs) for the storage policy — the toggle preserves all unknown top-level keys (`mcpServers`, `env`, `hooks`, ...) verbatim through a JSON round-trip.

## Configuration

See [[Configuration-Reference]] for every key the screen edits. The screen does not introduce its own settings — it edits the same TOML you would edit by hand. Saving from the screen rewrites `maestro.toml` (plus, for the Caveman row, `.claude/settings.json`).

## Caveats / known limits

- Plugins (`[[plugins]]`) and named modes (`[modes.<name>]`) are **not** edited from the Settings screen today — they remain hand-edited in `maestro.toml`. The screen lists them read-only when present.
- Validation is per-field, not cross-field — a config that is internally consistent but semantically wrong (e.g. a `total_usd` budget below `per_session_usd`) won't be flagged here.
- Saving rewrites `maestro.toml` with the parsed-then-serialized layout, which may rearrange comments and grouping. If you have hand-tuned ordering, edit the file directly.
- Theme overrides inside `[tui.theme.overrides]` are exposed as a flat list of color keys; an unknown key is preserved on save but not validated against the theme's allowed list.

## Related

- [[Configuration-Reference]] — full TOML schema for every editable value.
- [[Feature-TurboQuant-Compression]] — its tab is the easiest way to flip TurboQuant on.
- [[Feature-Mascot]] — exposed via the `[tui]` keys reachable from the Theme/Layout/Advanced tabs.
- [[Keyboard-Shortcuts]] — the shortcut to open Settings and the in-screen navigation keys.
