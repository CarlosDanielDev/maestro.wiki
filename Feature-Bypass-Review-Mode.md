# Bypass Review Mode

> **DANGER.** Bypass mode passes `--dangerously-skip-permissions` to the Claude subprocess and auto-accepts review corrections without per-suggestion confirmation. **Edits, commits, and pushes are applied without review.** Use only on branches you can throw away. Treat it like `rm -rf` — it is a sharp tool, and you are responsible for the cut.

## What it is

A session-only escape hatch that disables the per-suggestion confirmation prompt during PR Review Automation, *and* tells the Claude subprocess to skip its own permission prompts. It exists for two cases: catching up on a long backlog of low-stakes review concerns, and running maestro inside a sandbox where prompts would block forever.

The implementation is the [`BypassController`](https://github.com/CarlosDanielDev/maestro/blob/main/src/review/bypass.rs). It is structurally illegal-state-unrepresentable — there is no `Permanent` variant, no CLI flag that sticks across sessions, and no config key that can pin it on. Every state change is written to the audit log, and `auto_disable_after_cycle` flips it back to `Off` once the current review cycle ends.

## When to use it

- You trust the reviewer's suggestions and want to apply all of them in a long-running session.
- You are running maestro inside CI or a container where interactive prompts would hang.
- You are working on a throwaway branch and want minimum friction for an experiment.

**Do NOT use it on branches you intend to ship without further human review.** Even with the audit log, "I'll just look at the commits later" rarely survives contact with a long Friday afternoon.

## How to use it

Enable for the current run only:

```bash
maestro run --milestone "v0.17.0" --bypass-review
```

`--bypass-review` is a global flag declared in [`src/cli.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs). It is *session-only*: it can never be persisted as a default. The TUI surfaces an obvious header indicator when bypass is active so you know mid-session.

Programmatically, the controller exposes:

- `enable_session(source, pr)` — turn it on, source tagged as `cli`, `tui`, or `config`.
- `disable(pr, source)` — idempotent off-switch.
- `auto_disable_after_cycle(pr)` — automatically called when a review cycle ends.
- `permission_mode()` — returns `"bypassPermissions"` while active, `"default"` otherwise; the session pool uses it to construct the Claude subprocess args.

Every transition writes an `AuditEntry::bypass_toggled` so you can replay later who turned it on, when, and against which PR.

## Configuration

There is no `[bypass]` section. By design, bypass cannot be set as a default in `maestro.toml`; the only way to turn it on is the `--bypass-review` CLI flag (or, in the future, an explicit TUI toggle that records the same audit entry). See [[Configuration Reference]] — `permission_mode = "bypassPermissions"` under `[sessions]` is a separate, broader Claude-subprocess switch and is documented there with its own warning.

## Caveats / known limits

- Bypass propagates to *every* session in the run — it is global to the maestro process, not per-session.
- The audit log is local-only (file under the maestro state dir). It survives crashes but does not get pushed anywhere automatically.
- `auto_disable_after_cycle` is called at end-of-cycle; it does not protect against catastrophic mid-cycle damage. There is no rollback.
- Accepting a destructive suggestion ("delete this directory") still does the destructive thing — bypass disables the *prompt*, not the action.

## Related

- [[Feature PR Review Automation|Feature-PR-Review-Automation]] — the review pipeline bypass mode operates over.
- [[Configuration Reference]] — `[sessions] permission_mode` is the broader Claude-subprocess permission switch.
- [[Architecture]] — where the controller sits in the review pipeline.
- [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]] — "How do I confirm bypass is off?"
