# Feature: Mode System

## What it is

The **mode system** lets every agent session run with a different system prompt, allowed-tool list, and permission level. Maestro ships with three built-in modes — `orchestrator`, `vibe`, and `review` — and lets you define custom modes in `maestro.toml`. The mode is selected per-issue via the `maestro:mode:<name>` label, falling back to `default_mode` from the config when no label is present.

> **Heads-up.** As of v0.26.0 the **recommended path for multi-agent flows is team presets**, not `[modes.*]`. The two coexist — `[modes.*]` stays supported and is not deprecated — but new work should prefer [[Team Orchestration]]. A future `assist` command will convert `[modes.*]` to team presets automatically (deferred; see [ROADMAP.md](https://github.com/CarlosDanielDev/maestro/blob/main/ROADMAP.md)).

Source: [`src/modes/mod.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/modes/mod.rs), [`src/config.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/config.rs) (the `ModeConfig` struct and `[modes]` table).

## When to use it

- You want code-writing issues to use the full toolset, but review-only issues to run with `Read`/`Grep`/`Glob`/`Bash` and `permission_mode = "plan"`.
- You want issues labeled `documentation` to skip the architect→QA sequence and run in vibe-coding mode.
- You're triaging issues from multiple stakeholders and want each team's tickets to use a different system prompt.
- You're experimenting with prompt strategies and need a fast way to A/B test without rebuilding maestro.

## How to use it

**1. Pick a built-in mode for an issue**: add the label `maestro:mode:review` (or `:vibe`, `:orchestrator`) to the GitHub issue. The label is parsed by [`mode_from_labels`](https://github.com/CarlosDanielDev/maestro/blob/main/src/modes/mod.rs) at session-start time.

**2. Define a custom mode** in `maestro.toml`:

```toml
[modes.docs-only]
system_prompt = "You are a documentation writer. Edit only Markdown files."
allowed_tools = ["Read", "Edit", "Write", "Glob"]
permission_mode = "default"
```

Then label issues with `maestro:mode:docs-only`.

**3. Set a default for unlabeled issues** via `[sessions] default_mode = "orchestrator"`.

The resolution order is **config-defined modes first, built-ins second** — overriding `orchestrator` in `[modes.orchestrator]` replaces the built-in (which is empty by default; the orchestrator persona is supplied through `CLAUDE.md`, not the mode prompt).

## Configuration

See `[modes]` and `[sessions] default_mode` in [[Configuration-Reference]].

The three built-in modes are defined in code:

| Mode | System prompt | Allowed tools | Permission |
|------|---------------|---------------|------------|
| `orchestrator` | empty (relies on `CLAUDE.md`) | all | session default |
| `vibe` | empty (relies on `CLAUDE.md`) | all | session default |
| `review` | "You are a code reviewer..." | Read, Grep, Glob, Bash | `plan` |

## Caveats / known limits

- The `--mode` CLI flag is reserved but not yet wired (`resolve_mode` is annotated `#[allow(dead_code)]` for that path) — for now, mode selection is label-driven.
- The `[modes]` table is empty in the example `maestro.toml`; your overrides only appear once you add them.
- A typo in a `maestro:mode:<name>` label that doesn't match any built-in or config-defined mode resolves to `None` and the session falls back to `default_mode`. There is no warning surfaced today — double-check label spelling.
- `system_prompt` in a mode is **appended** to the standard maestro session prompt; it does not replace it.

## Related

- [[Feature-Plugin-System]] — pairs well with mode-aware hook scripts.
- [[Feature-Bypass-Review-Mode]] — `--bypass-review` is orthogonal to modes.
- [[Configuration-Reference]] — full schema for `[modes]` and `[sessions]`.
- [[Architecture]] — where mode resolution sits in the session-start pipeline.
