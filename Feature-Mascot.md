# Feature: Mascot

## What it is

Maestro's **mascot** is a small animated character rendered in the corner of the dashboard whose mood reflects the live state of your session pool. It can render in two styles: **sprite** (1-bit pixel art via half-block encoding) or **ascii** (legacy Unicode block-character art). The mascot has six visual states — `Idle`, `Conducting`, `Thinking`, `Happy`, `Sleeping`, `Error` — derived from the aggregate status of all running sessions.

Source: [`src/mascot/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/mascot/mod.rs) (`state.rs` defines the states; `animator.rs` manages frame timing; `widget.rs` renders into a ratatui frame; `sprites/` holds the pixel-art assets).

## When to use it

- You want at-a-glance feedback on session pool health from your peripheral vision.
- You're recording a demo and want a friendlier dashboard than raw tables.
- You're working solo on a long milestone run and want a live "is it still going?" indicator without watching the activity log.

## How to use it

**Toggle on/off** via `maestro.toml`:

```toml
[tui]
show_mascot = true            # default
mascot_style = "sprite"       # "sprite" (default) | "ascii"
```

**State derivation** is automatic — no user action required. The dashboard derives the current mood from the aggregate session statuses each frame ([`derive_dashboard_mascot_state`](https://github.com/CarlosDanielDev/maestro/blob/main/src/mascot/mod.rs)) using priority: `Error > Conducting > Happy > Idle`:

| State | Triggered by |
|-------|--------------|
| `Idle` | No sessions, or sessions present but none running and not all completed |
| `Conducting` | One or more sessions in `Running` or `Spawning` |
| `Happy` | All sessions completed (auto-reverts to `Idle` after 2 seconds) |
| `Error` | Any session in `Errored` |
| `Thinking` | Reserved for future explicit triggers (not auto-derived today) |
| `Sleeping` | Reserved for future explicit triggers (not auto-derived today) |

The `mascot_style` field is serialized as lowercase (`"sprite"` / `"ascii"`) in TOML — see [`MascotStyle`](https://github.com/CarlosDanielDev/maestro/blob/main/src/mascot/mod.rs).

## Configuration

See `[tui] show_mascot` and `[tui] mascot_style` in [[Configuration-Reference]].

## Caveats / known limits

- The half-block sprite renderer assumes a terminal that supports Unicode block characters (`▀▄█▌▐`). Older terminals or non-UTF-8 locales should switch to `mascot_style = "ascii"`.
- The mascot footprint is fixed at 6 rows by a few columns; it's tucked into the dashboard layout and doesn't resize. On very narrow terminals, set `show_mascot = false` to reclaim that area.
- `Thinking` and `Sleeping` are defined in code but not yet auto-driven by the dashboard derivation — they'll start firing once explicit triggers are wired (e.g., `Thinking` when Claude is in an extended-thinking block).
- The mascot does not drive any user-facing notifications; it is purely a TUI indicator.

## Related

- [[Feature-TUI-Dashboard]] — the dashboard that hosts the mascot widget.
- [[Feature-Settings-Screen]] — the in-TUI Settings panel exposes the mascot toggle.
- [[Configuration-Reference]] — `[tui]` section.
