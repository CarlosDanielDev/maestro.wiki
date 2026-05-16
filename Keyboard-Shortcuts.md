# Keyboard Shortcuts

All keys handled by the Maestro TUI, grouped by context. Sources: [src/tui/input_handler.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/input_handler.rs), [src/tui/navigation/keymap.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/navigation/keymap.rs), and the per-screen handlers under [src/tui/screens/](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/).

Inside the TUI you can press `?` (or `F1`) at any time to open a context-aware help overlay that lists the keys active on the current screen.

## Global

These keys are always handled, regardless of which screen is active.

| Key | Action |
|-----|--------|
| `Ctrl+C` | Emergency exit. Kills all sessions immediately. |
| `Ctrl+X` | Equivalent emergency exit. |
| `q` | Trigger the confirm-exit overlay (text-input modes consume `q` instead). |
| `F1` / `?` | Open or close the help overlay. |
| `Ctrl+Q` | Toggle the TurboQuant feature flag (status bar `TQ` badge updates). |
| `Shift+Q` | Open the TurboQuant A/B savings dashboard. |
| `Shift+C` | Open the auto-review concerns panel when one is pending. |
| `Ctrl+B` | Toggle bypass-review mode (opens the safety overlay first). |
| `[g]` | Toggle the agent-graph view (default-on since v0.26.0) vs. the legacy panel layout. See [[Feature TUI Dashboard|Feature-TUI-Dashboard]]. |

See [[Feature-TurboQuant-Compression]] and [[Feature-Bypass-Review-Mode]].

## Help Overlay

Active while the help overlay is open.

| Key | Action |
|-----|--------|
| `?` / `Esc` / `F1` | Close the overlay. |
| `j` / `Down` | Scroll down. |
| `k` / `Up` | Scroll up. |
| `PageDown` / `PageUp` | Page through long key lists. |
| `/` | Toggle search mode (type to filter). |
| `Enter` (in search) | Apply filter. |
| `Esc` (in search) | Clear filter. |

## Overview Dashboard / Session Panel

The default screen when sessions are running.

| Key | Action |
|-----|--------|
| `Tab` | Cycle focus between panes. |
| `Esc` | Return to the previous screen. |
| `Enter` | Open detail / execute the focused action. |
| `1`-`9` | Jump directly to session detail by index. |
| `p` / `F9` | Pause all running sessions (`SIGSTOP`). |
| `r` | Resume all paused sessions (`SIGCONT`). |
| `k` / `F10` | Kill the selected session. |
| `c` | Copy the focused agent's last response to the clipboard (dimmed when there is nothing to copy or while streaming). |
| `d` | Toggle the activity log. |
| `f` / `F3` | Full-screen view for the selected session. |
| `$` / `F4` | Open the cost dashboard. |
| `t` / `F5` | Open the token dashboard. |
| `Tab` / `F6` | Cycle through view modes (split, vertical, horizontal). |
| `S` / `F2` | Open the session-summary screen. |
| `Up` / `Down` | Scroll the focused session panel. |
| `Shift+Up` / `Shift+Down` | Scroll the activity log. |
| Mouse wheel | Scroll the focused panel. |

See [[Feature-TUI-Dashboard]] and [[Feature-Cost-and-Token-Dashboards]].

## Home Screen

The idle landing screen shown when no sessions are running.

| Key | Action |
|-----|--------|
| `i` | Open the issue browser. |
| `m` | Open the milestone overview. |
| `c` | Open the cost dashboard. |
| `R` | Refresh work suggestions. |
| `j` / `Down` | Move selection down. |
| `k` / `Up` | Move selection up. |
| `Enter` | Execute the selected action. |

See [[Feature-Home-and-Landing-Screens]].

## Issue Browser

| Key | Action |
|-----|--------|
| `j` / `Down` | Move cursor down. |
| `k` / `Up` | Move cursor up. |
| `Space` | Toggle multi-select on the current issue. |
| `Enter` | Launch session(s) for selected issue(s). |
| `/` | Enter label / text filter mode. |
| `m` | Enter milestone-filter mode. |
| `Esc` | Exit filter mode or go back. |

See [[Feature-Issue-Browser]].

## Milestone Overview

| Key | Action |
|-----|--------|
| `j` / `Down` | Move cursor down. |
| `k` / `Up` | Move cursor up. |
| `Enter` | Browse issues in the selected milestone. |
| `r` | Run all open issues in the selected milestone. |
| `Esc` | Go back. |

See [[Feature-Milestone-Mode-and-Continuous]].

## Prompt Input

Active inside the free-text prompt and inside the wizards.

| Key | Action |
|-----|--------|
| `Enter` | Submit prompt and launch session. |
| `Shift+Enter` | Insert a newline. |
| `Ctrl+V` | Paste from the clipboard (text or image). |
| `Tab` / `Shift+Tab` | Move focus between fields. |
| `a` (in attachment list) | Add an image attachment. |
| `d` (in attachment list) | Remove the selected attachment. |
| `Esc` | Cancel and return to the previous screen. |

See [[Feature-Issue-and-Milestone-Wizards]].

## Settings Screen

| Key | Action |
|-----|--------|
| `j` / `k` (or arrow keys) | Move between settings rows. |
| `Enter` / `Space` | Toggle the focused boolean / cycle the focused enum. |
| `s` | Save changes back to `maestro.toml`. |
| `Esc` | Discard changes and return. |

See [[Feature-Settings-Screen]].

## Completion Summary

Shown when all sessions in a run finish (skipped if `--once` was passed).

| Key | Action |
|-----|--------|
| `Enter` / `Esc` | Dismiss and return to the dashboard. |
| `i` | Open the issue browser to launch more work. |
| `r` | Open the prompt-input screen for a new free-text run. |
| `d` | Return to the dashboard. |
| `q` | Open the confirm-exit overlay. |
| `l` | Jump to the log viewer for the first session. |
| `f` | Apply the focused fix suggestion (conflict fix or gate fix). |
| `j` / `Down` | Move down through fix suggestions. |
| `k` / `Up` | Move up through fix suggestions. |

## Continuous Pause Overlay

Triggered when `maestro run --continuous` hits a failure.

| Key | Action |
|-----|--------|
| `s` | Skip the failed issue and advance. |
| `r` | Retry the failed issue. |
| `q` | Quit continuous mode. |

## Log Viewer

| Key | Action |
|-----|--------|
| `Esc` | Return to the dashboard. |
| `j` / `Down` | Scroll down one line. |
| `k` / `Up` | Scroll up one line. |
| `g` | Jump to the top. |
| `G` | Jump to the bottom. |

## Session Switcher

| Key | Action |
|-----|--------|
| `Up` / `Down` | Move through the session list. |
| `Enter` | Open detail for the selected session. |
| `Esc` | Close the switcher. |

## Confirm Kill Overlay

| Key | Action |
|-----|--------|
| `y` / `Enter` | Confirm and kill. |
| `n` / `Esc` | Cancel. |

## Upgrade Banner

Shown when [src/updater](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater) detects a new release.

| Key | Action |
|-----|--------|
| `u` | Download and install the upgrade. |
| `y` (after download) | Restart Maestro into the new version. |
| `n` / `Esc` | Dismiss the banner. |

## F-Key Bar

The bottom status bar advertises the current mode's F-key bindings. The labels are pulled from `FKeyRelevance` entries in [src/tui/navigation/keymap.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/navigation/keymap.rs); inactive entries are dimmed.

| Key | Default Label |
|-----|---------------|
| `F1` | Help |
| `F2` | Summary |
| `F3` | Full |
| `F4` | Costs |
| `F5` | Tokens |
| `F6` | Deps |
| `F9` | Pause |
| `F10` | Kill |

`Alt+X` (sometimes shown as `^X`) is an alias for the emergency exit.

## TurboQuant

| Key | Action |
|-----|--------|
| `Ctrl+Q` | Toggle TurboQuant on/off; activity log records the change. |
| `Shift+Q` | Open the TurboQuant savings A/B dashboard. |

See [[Feature-TurboQuant-Compression]].

## Cross-references

- [[Feature-TUI-Dashboard]]
- [[Feature-Issue-Browser]]
- [[Feature-Milestone-Mode-and-Continuous]]
- [[Feature-Settings-Screen]]
- [[CLI Reference]]
