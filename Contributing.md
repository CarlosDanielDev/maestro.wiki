# Contributing

Maestro is built in public on [github.com/CarlosDanielDev/maestro](https://github.com/CarlosDanielDev/maestro). This page covers the local dev setup, the engineering guardrails the project enforces, and how a change becomes a merged PR.

## Dev environment

Clone, build, test:

```bash
git clone https://github.com/CarlosDanielDev/maestro.git
cd maestro
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt
```

MSRV is **Rust 1.89** (pinned in [Cargo.toml](https://github.com/CarlosDanielDev/maestro/blob/main/Cargo.toml)). The project uses Rust 2024 edition. CI installs the same toolchain in [`.github/workflows/ci.yml`](https://github.com/CarlosDanielDev/maestro/blob/main/.github/workflows/ci.yml).

For TUI work, prefer iterating against `cargo run -- run --prompt "..."` so you can drive the binary with real input. Snapshot tests for ratatui rendering live under [`src/tui/snapshot_tests/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui) and use [insta](https://insta.rs/).

## Running locally

```bash
cargo run -- doctor                      # preflight
cargo run -- run --prompt "..."          # ad-hoc session
cargo run -- run --issue 42 --once       # CI-style
cargo run -- queue                       # show ready issues
cargo run -- cost                        # spend report
```

## Engineering principles (the short list)

The full guardrails document is [`docs/RUST-GUARDRAILS.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/RUST-GUARDRAILS.md). The headlines:

1. **Errors at boundaries vs. seams.** `anyhow::Result` at top-level boundaries; typed enums (`thiserror`) at module seams that callers must branch on. No new `unwrap()`, `expect()`, or `panic!()` in production code paths.
2. **Async discipline.** No blocking calls inside async tasks; use bounded channels; explicit shutdown paths. Never hold a `Mutex` across an `await`.
3. **Unsafe is denied at the crate root.** Any new `unsafe` block needs an ADR, an inline `// SAFETY:` justification, an `#[allow(unsafe_code)]` annotation, and two reviewers.
4. **Test discipline.** TDD where the harness allows it. Inline `#[cfg(test)] mod tests` for unit tests, [`src/integration_tests/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/integration_tests) for in-crate integration, [`tests/`](https://github.com/CarlosDanielDev/maestro/blob/main/tests) for cargo integration. Trait-based fakes for IO. `insta` snapshots for TUI rendering.
5. **Dependency hygiene.** MSRV is pinned, no version wildcards, license allow-list, `cargo deny` enforced in CI.

## Canonical templates layer (v0.28.0+)

Slash commands (`/implement`, `/pushup`, `/simplify`, etc.) are authored **once** in `.maestro/templates/` and rendered per-provider into `.claude/commands/*.md` (and equivalents) by `maestro sync-templates`. Rendered files carry an `AUTO-GENERATED` banner and must not be edited directly.

```bash
$EDITOR .maestro/templates/commands/implement.md   # canonical edit
maestro sync-templates                              # re-render
maestro sync-templates --check                      # what CI runs
```

CI rejects PRs with drift. See [[Template Sync Engine]] for the narrative or [`docs/templates.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/templates.md) for the reference. The subagent registry source of truth is `.maestro/templates/manifest.toml` (`[[subagents]]`); add new agents there, not by hand in rendered files.
6. **Style.** `rustfmt` and `clippy` are non-negotiable. Files target ≤ 400 lines (enforced by [`scripts/check-file-size.sh`](https://github.com/CarlosDanielDev/maestro/blob/main/scripts/check-file-size.sh); allowlisted exceptions live in `scripts/allowlist-large-files.txt` with a deadline).
7. **Logging.** Use [`tracing`](https://docs.rs/tracing) instead of `println!` / `eprintln!`. The `tracing-subscriber` env-filter is wired in.
8. **Architecture layers.** [`scripts/check-layers.sh`](https://github.com/CarlosDanielDev/maestro/blob/main/scripts/check-layers.sh) enforces module-boundary rules from [`scripts/architecture-layers.yml`](https://github.com/CarlosDanielDev/maestro/blob/main/scripts/architecture-layers.yml).

## TDD loop

Maestro uses a strict RED → GREEN → REFACTOR cycle for production work:

1. **RED** — write a failing test that defines the expected behavior. Run `cargo test`; verify it fails.
2. **GREEN** — write the minimum code that turns the test green. No premature abstractions.
3. **REFACTOR** — clean up while tests stay green.

Trait-based fakes are how IO is decoupled. See `ProjectDetector` in [`src/init/detector.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/init/detector.rs) for the canonical pattern: a production type and a test-only fake behind the same trait.

## Issue workflow (Definition of Ready)

Every issue must satisfy the **Definition of Ready** before work begins. The GitHub issue templates ([`.github/ISSUE_TEMPLATE/`](https://github.com/CarlosDanielDev/maestro/blob/main/.github/ISSUE_TEMPLATE)) enforce these required sections:

| Section | Feature | Bug |
|---|---|---|
| Overview | Required | Required |
| Current Behavior | — | Required |
| Expected Behavior | Required | Required |
| Steps to Reproduce | — | Required |
| Acceptance Criteria | Required | Required |
| Files to Modify | Required | Optional |
| Test Hints | Required | Optional |
| Blocked By | Required | Required |
| Definition of Done | Required | Required |

`Blocked By` is **mandatory** and accepts either `- None` or one-or-more `- #NNN` (or `- owner/repo#NNN`) entries. Free prose is rejected. Milestones likewise must include a `## Dependency Graph (Implementation Order)` block with `Level 0`/`Level 1`/etc. and a `Sequence:` line.

## Label conventions

| Label | Meaning |
|-------|---------|
| `maestro:ready` | Queued and ready for a session |
| `maestro:in-progress` | A session is running |
| `maestro:done` | Completed; PR opened |
| `maestro:failed` | Session errored |
| `priority:P0` / `P1` / `P2` | Scheduling priority |
| `mode:orchestrator` / `mode:vibe` | Forces the session mode |
| `blocked-by:#N` | Hard dependency on issue N |

`blocked-by:` can also be declared in the issue body (case-insensitive); the dependency graph is built from both sources.

## PR conventions

- One issue per PR. PRs that bundle unrelated work get split.
- Title format: `<type>(<scope>): <short summary>` — e.g. `feat(session): add fork depth limit`.
- The body explains the **why**, not just the diff. Acceptance criteria from the issue should map to checked boxes.
- No "Generated with Claude Code" or `Co-Authored-By: Claude …` footers in commit messages or PR bodies — strict project policy.
- CI must be green: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, file-size and layer checks.

## Self-hosting

Maestro is built using Maestro: most issues are implemented by `maestro run --issue <N>`. The `.claude/` directory at the repo root contains the CLAUDE.md, agents, and skills the project's own sessions inherit. See [Integration with `.claude/`](https://github.com/CarlosDanielDev/maestro/blob/main/README.md) in the README for the high-level shape.

## Where to ask

- [GitHub Issues](https://github.com/CarlosDanielDev/maestro/issues) for bugs, features, and proposals.
- [GitHub Discussions](https://github.com/CarlosDanielDev/maestro/discussions) for open-ended questions.
