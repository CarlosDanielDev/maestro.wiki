# TurboQuant Compression

## What it is

TurboQuant is Maestro's experimental context-compression pipeline for long-running Claude sessions. It quantizes embedding vectors so the equivalent of a multi-megabyte context window survives at a fraction of the token cost. The pipeline combines **PolarQuant** (recursive polar-angle vector quantization) with a **QJL** (Quantized Johnson–Lindenstrauss) sign-bit residual sketch and an optional re-injection adapter that hands the compressed state back to a forked session. See [src/turboquant/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/mod.rs) for the pipeline header and [src/turboquant/types.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/turboquant/types.rs) for the public types.

## When to use it

- Sessions that routinely brush up against the model's context window.
- Long milestone runs where the same agent threads accumulate large tool output.
- Fork hand-offs (paired with [[Feature-Context-Overflow-and-Forking]]) where you need a compact summary to pass between session generations.
- As a controlled experiment — bit-width and strategy can be tuned per workload.

Skip it on short prompt-mode runs; the overhead is not worth it.

## How to use it

**Static configuration.** Add a `[turboquant]` section to `maestro.toml`:

```toml
[turboquant]
enabled = false
bit_width = 4
strategy = "turboquant"
apply_to = "both"
auto_on_overflow = false
fork_handoff_budget = 2048
system_prompt_budget = 4096
knowledge_budget = 1024

[flags]
turboquant = true
```

**Runtime toggle.** Press `Ctrl+Q` from any TUI screen to enable or disable TurboQuant for the running session pool. The status bar shows a `TQ` badge — green when active, dim when off.

**Strategy comparison** (lifted from [README.md](https://github.com/CarlosDanielDev/maestro/blob/main/README.md)):

| Strategy | Compression | Quality | Best For |
|----------|-------------|---------|----------|
| `turboquant` | Highest (3–4x at 4-bit) | Best (PolarQuant + QJL residual) | Default workloads |
| `polarquant` | Medium (2–3x) | Good (angle-only) | Quality-sensitive runs |
| `qjl` | Fast (~2x) | Lower (sign-bit only) | Tolerant batch jobs |

`apply_to` controls which key/value components are compressed: `"keys"`, `"values"`, or `"both"`.

**Dashboards.** Two dashboards expose TurboQuant state:

- **Token Dashboard** — reachable via `t` or `F5`. Shows raw token usage per session, with a TQ column when compression is active. Source: [src/tui/token_dashboard.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/token_dashboard.rs).
- **TurboQuant Savings Dashboard** — reachable via `Shift+Q`. Shows estimated savings from projection rows and **actual** savings when fork-handoff compression has populated per-session metrics. Header text changes from "Estimated Savings (projection)" to "Actual Savings" once real data is available. Source: [src/tui/turboquant_dashboard.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/turboquant_dashboard.rs).

See [[Feature-Cost-and-Token-Dashboards]] for the full dashboard tour.

**Benchmarking.** Run the built-in benchmark to compare strategies on your hardware:

```
maestro turboquant benchmark --dim 768 --bits 4
```

The subcommand entry point is in [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs) (`TurboQuant { action }`).

## Configuration

Every key shown in the example block above is documented under the `[turboquant]` section of [[Configuration-Reference]]. The `[flags] turboquant` toggle is documented in the same page under `[flags]`.

Notable budget keys:

- `fork_handoff_budget` — caps tokens in the compressed handoff prompt sent to a forked session (`0` = unlimited).
- `system_prompt_budget` — caps tokens in the compacted system prompt injected on session promotion.
- `knowledge_budget` — caps tokens in the `.maestro/knowledge.md` snippet injected per session.

## Caveats / known limits

- TurboQuant is **experimental** — `enabled` defaults to `false`. Treat output quality regressions as expected when running aggressively (e.g. 2-bit on the `qjl` strategy).
- Dropping `bit_width` below 4 trades fidelity for compression aggressively; if compressed sessions look degraded, raise it back to 6 or 8.
- The `polarquant` strategy preserves direction but not magnitude residual; choose it when angle-similarity is the only similarity that matters.
- Real (vs projected) savings only populate after fork-handoff compression runs (see issue #343).
- TurboQuant is not a substitute for keeping prompts focused — it is a backstop, not a license to bloat.

## Related

- [[Feature-Context-Overflow-and-Forking]] — TurboQuant integrates with the auto-fork path when `auto_on_overflow = true`.
- [[Feature-Cost-and-Token-Dashboards]] — Token + TurboQuant Savings dashboards.
- [[Configuration-Reference]] — `[turboquant]` and `[flags]` sections.
- [[CLI-Reference]] — `maestro turboquant benchmark` subcommand.
