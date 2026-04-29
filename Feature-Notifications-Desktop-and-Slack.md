# Notifications: Desktop and Slack

## What it is

When something important happens to a session — a critical failure, a budget breach, a blocker — maestro can fire a desktop notification and/or post to Slack so you don't have to babysit the TUI. The notification subsystem ranks events by severity (`Info` / `Warning` / `Critical` / `Blocker`) and only the higher ranks promote to a desktop alert or banner.

Code lives in [src/notifications/](https://github.com/CarlosDanielDev/maestro/blob/main/src/notifications/): `dispatcher.rs` is the entry point, `desktop.rs` and `slack.rs` are the channel implementations, and `types.rs` holds the `InterruptLevel` and `Notification` definitions.

## When to use it

- You run long milestone batches with `--continuous` and want to walk away from the terminal without missing failures.
- You're collaborating with a team and want session outcomes posted to a Slack channel automatically.
- You want a quiet TUI by default but a hard interrupt when budgets break or all retries are exhausted.

## How to use it

### Desktop notifications

Native desktop alerts are on by default. They surface only `Critical` and `Blocker` events so the dock isn't spammed by every small status change:

```toml
[notifications]
desktop = true
```

Implementation uses the OS-level notification facility on macOS, Linux (libnotify-compatible), and Windows. If your environment doesn't support desktop notifications, the dispatcher silently skips that channel.

### Slack

```toml
[notifications]
slack = true
slack_webhook_url = "https://hooks.slack.com/services/..."
slack_rate_limit_per_min = 10
```

Test the integration end-to-end with `maestro test-slack` (the subcommand sends a sample `Critical` event to the configured webhook). The rate limiter is in-process and applies per minute; it is intentionally low to avoid spamming a channel during a flapping CI run.

Webhook URLs are secrets — store them outside version control. Either keep `maestro.toml` out of commits (it is in many of the project's local setups) or template the URL via an environment variable in your shell.

### Severity model

```rust
pub enum InterruptLevel {
    Info,     // logged but no interruption
    Warning,  // budget alerts, retries happening
    Critical, // all retries exhausted, CI failure
    Blocker,  // dependency cycle, all sessions failed, budget exceeded
}
```

`InterruptLevel::should_notify_desktop()` returns true only for `Critical | Blocker`. `should_show_banner()` likewise only triggers a TUI banner at those levels. `Info` and `Warning` go to the activity log only — see [src/notifications/types.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/notifications/types.rs).

A `Notification` carries a `level`, `title`, `message`, and a `dismissed` flag. Once dismissed in the TUI, it is removed from the list but kept in the activity log for audit.

## Configuration

See the `[notifications]` section of `[[Configuration-Reference]]`. The relevant keys are `desktop`, `slack`, `slack_webhook_url`, and `slack_rate_limit_per_min`.

## Caveats / known limits

- The Slack channel is a webhook only — it does not currently consume messages back from Slack (no `/maestro` slash commands, no thread interactions).
- Webhooks are unauthenticated by design; treat the URL as a credential. Anyone with it can post to your channel.
- Desktop notifications are best-effort. On Linux, missing `libnotify` makes them no-ops; the dispatcher continues without erroring.
- Rate-limit windows reset every minute on a fixed schedule, not a sliding window — bursts at the boundary may exceed the configured limit by one or two messages.

## Related

- `[[Feature-Sessions-and-Pool]]`
- `[[Feature-Completion-Gates]]`
- `[[Feature-Milestone-Mode-and-Continuous]]`
- `[[Configuration-Reference]]`
- `[[CLI-Reference]]`
