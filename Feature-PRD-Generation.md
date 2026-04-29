# PRD Generation

## What it is

`maestro prd` produces a Product Requirements Document for an existing codebase by analyzing it with Claude and persisting a structured PRD model that other Maestro tooling can consume. The interactive PRD module is documented in [src/prd/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/prd/mod.rs); it stores its output at `<repo_root>/.maestro/prd.toml` and can export to markdown for sharing.

The CLI variant is defined in [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs#L187-L204) and dispatched into [`adapt::cmd_prd`](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/mod.rs).

## When to use it

- Before running [[Feature-Adapt-Pipeline]] when no PRD exists yet — adapt's planner consumes the PRD to scope milestones.
- When you want a sharable, structured snapshot of "what this project is and where it's going" without hand-writing one.
- When syncing a PRD between local files, GitHub Issues, and/or Azure DevOps work items — the `--source` flag handles the round-trip.

## How to use it

**Generate a PRD for the current directory:**

```
maestro prd
```

The PRD is written to `.maestro/prd.toml` and (depending on `--source`) mirrored to a remote backing store.

**Overwrite an existing PRD without confirmation:**

```
maestro prd --force
```

**Pick the PRD storage location** with `--source`:

- `local` (default) — `.maestro/prd.toml` in the repo.
- `github` — a GitHub Issue tagged as the canonical PRD.
- `azure-devops` — an Azure DevOps work item.
- `both` — local file plus the configured remote.

The source enum lives in [src/adapt/prd_source.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/prd_source.rs).

**Pick a model** with `--model sonnet|opus|...` (default is whatever `[sessions] default_model` resolves to).

**Pick a different path** with `--path <dir>` if the project root isn't your current directory.

The PRD module also exposes:

- `prd::model` — the in-memory `Prd` data structure (see [src/prd/model.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/prd/model.rs)).
- `prd::store` — TOML persistence layer (see [src/prd/store.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/prd/store.rs)).
- `prd::export` — markdown rendering for sharing or pasting into a GitHub Issue (see [src/prd/export.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/prd/export.rs)).
- `prd::sync` — round-trip sync between local + remote sources (see [src/prd/sync.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/prd/sync.rs)).

## Configuration

PRD generation honors the global `[provider]` block in `maestro.toml` (which determines remote-source semantics — GitHub vs Azure DevOps) and the `[sessions]` defaults for model selection. There is no dedicated `[prd]` config table; see [[Configuration-Reference]] for the relevant sections.

Outputs:

- `.maestro/prd.toml` — canonical structured store.
- Markdown export — generated on demand via the export module.

## Caveats / known limits

- The PRD is the planner's input for [[Feature-Adapt-Pipeline]]. Garbage in, garbage out — review the generated PRD before running `maestro adapt`.
- `--force` overwrites the local file. There is no version history maintained by Maestro itself; rely on git for that.
- `--source github`/`azure-devops` writes a remote artifact; ensure provider auth (`gh auth login` or `az login`) is configured first.
- Cost is non-trivial for large repos because the analyzer reads broadly; budget caps apply (see `[budget]` in [[Configuration-Reference]]).
- The TUI screen referenced in `src/prd/mod.rs` is interactive; for headless automation prefer the CLI flags shown above.

## Related

- [[Feature-Adapt-Pipeline]] — consumes the PRD to plan milestones and issues.
- [[Feature-Multi-Provider-GitHub-Azure]] — controls where remote PRDs live.
- [[Configuration-Reference]] — `[provider]`, `[sessions]`, `[budget]`.
- [[CLI-Reference]] — full flag table for `maestro prd`.
