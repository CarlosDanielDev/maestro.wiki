# Sanitize

## What it is

`maestro sanitize` is a two-phase static and AI-assisted analyzer that surfaces dead code and Fowler-catalog code smells in a Rust codebase. It produces a `SanitizeReport` containing findings classified by `Severity` (Critical / Warning / Info) and `SmellCategory` (UnusedFunction, UnusedStruct, LongMethod, FeatureEnvy, DuplicatedCode, etc.). The implementation lives in [src/sanitize/](https://github.com/CarlosDanielDev/maestro/tree/main/src/sanitize) and the CLI variant is defined in [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs#L205-L226).

Pipeline:

1. **Phase 1 — Scanner** ([scanner.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/scanner.rs)) — `RustScanner` walks the project, parses Rust files, and finds dead-code candidates and structural smells.
2. **Phase 2 — Analyzer** ([analyzer.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/analyzer.rs)) — `ClaudeAnalyzer` does AI-assisted analysis to catch design smells the scanner can't (FeatureEnvy, ShotgunSurgery, etc.). Skippable with `--skip-ai`.
3. **Reporter** ([reporter.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/reporter.rs)) — formats output as text, JSON, or markdown.

There is a dedicated TUI screen at [src/sanitize/screen.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/screen.rs) for interactive triage.

> **Production vs experimental.** Everything described on this page is the production `maestro sanitize` CLI. The legacy/experimental sanitizer placeholder (`experimental-sanitizer` Cargo feature) is currently unimplemented in the repo — there is no separate `src/sanitizer.rs`. Use the production CLI.

## When to use it

- Pre-release sweeps to remove dead exports before tagging.
- Before a refactor, to surface `LargeClass` / `LongMethod` candidates worth splitting.
- In CI, with `--output json` and `--severity warning` (or higher) to fail the build on high-severity findings.
- During milestone planning to estimate cleanup work.

## How to use it

**Default scan (text report, all severities):**

```
maestro sanitize
```

**Restrict path:**

```
maestro sanitize --path crates/core
```

**Output format** (`text` default, `json`, or `markdown`):

```
maestro sanitize --output markdown > sanitize-report.md
```

**Severity floor** (`info` default, `warning`, or `critical`):

```
maestro sanitize --severity warning
```

**Skip AI Phase 2** (faster, scanner-only):

```
maestro sanitize --skip-ai
```

**Pick a model** for Phase 2:

```
maestro sanitize --model opus
```

The TUI screen mirrors the CLI options; from the dashboard, navigate to the sanitize screen to triage findings interactively.

## Configuration

Phase 2's model defaults to `sonnet` if `--model` is unset (see [src/sanitize/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/mod.rs)). There is no dedicated `[sanitize]` block in `maestro.toml`; the relevant knobs come from `[sessions]` (default model) and `[budget]` (cost caps for the AI phase). See [[Configuration-Reference]].

Output formats are enumerated by `OutputFormat` in [src/sanitize/config.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/config.rs); severity is enumerated by `Severity` in [src/sanitize/types.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/sanitize/types.rs).

## Caveats / known limits

- Rust-only today. The scanner is `RustScanner`; there is no JS/TS/Python equivalent.
- Phase 2 (AI analysis) costs tokens — gate it behind `--skip-ai` in CI loops if you only care about dead-code catches.
- False positives on `Unused*` categories happen when items are re-exported across crates or used only in macro expansions; review before deleting.
- Severity ordering is custom: Critical < Warning < Info (sorts critical first ascending). Don't assume natural enum ordering.
- The Phase 2 analyzer falls back gracefully on errors — if Claude is unavailable, the run continues with scan-only results.

## Related

- [[Feature-Doctor-and-Preflight]] — runs before sanitize-as-CI to ensure tools are installed.
- [[Feature-Cost-and-Token-Dashboards]] — track Phase 2 token spend.
- [[Configuration-Reference]] — `[sessions]`, `[budget]`.
- [[CLI-Reference]] — full flag table for `maestro sanitize`.
