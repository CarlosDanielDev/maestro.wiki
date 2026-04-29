# Cost and Token Dashboards

## What it is

Maestro ships three real-time dashboards that surface session economics from inside the TUI:

- **Cost Dashboard** ([src/tui/cost_dashboard.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/cost_dashboard.rs)) — budget gauge, summary stats, and per-session spend.
- **Token Dashboard** ([src/tui/token_dashboard.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/token_dashboard.rs)) — aggregate token usage by category (input/output/cache hits/cache writes) and a per-session breakdown.
- **TurboQuant Savings Dashboard** ([src/tui/turboquant_dashboard.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/turboquant_dashboard.rs)) — projected and actual savings produced by [[Feature-TurboQuant-Compression]]. Header text changes from "Estimated Savings (projection)" to "Actual Savings" once at least one session has populated real handoff metrics.

All three render against the active `Theme` (see [src/tui/theme.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/theme.rs)).

## When to use it

- Cost Dashboard: when you want to know how close the run is to the configured `[budget]` cap before spawning more sessions.
- Token Dashboard: when diagnosing why a single session is unusually expensive (cache hit ratio, output-token bloat).
- TurboQuant Savings Dashboard: when deciding whether to keep TurboQuant on, or when validating that a `bit_width` change actually saved tokens.

## How to use it

Open from the dashboard with these keys:

- `c` / `F4` — Cost Dashboard.
- `t` / `F5` — Token Dashboard.
- `Shift+Q` — TurboQuant Savings Dashboard.

`Esc` returns to the main split-pane dashboard.

The Cost Dashboard renders three vertical sections:

1. **Budget gauge** — fills as `total_cost / budget_limit` rises; turns red beyond `[budget].alert_threshold_pct`.
2. **Summary stats** — totals across the active pool.
3. **Per-session breakdown** — one row per `Session`, sorted by spend.

The Token Dashboard renders two sections — aggregate stats (using `format_tokens` from [src/util/formatting.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/util/formatting.rs)) and a per-session breakdown.

The TurboQuant Savings Dashboard groups rows into "actual" (real handoff data) and "projection" (theoretical from `bit_width`). The aggregate footer rolls both up via `AggregateSavings { total_saved_tokens, total_saved_usd, actual_count, projection_count }`.

## Configuration

- `[budget].per_session_usd` — ceiling per session.
- `[budget].total_usd` — pool-wide ceiling; drives the gauge.
- `[budget].alert_threshold_pct` — gauge colour transition point.
- `[turboquant].bit_width` — feeds savings projections on the TurboQuant dashboard.
- `[flags].turboquant` — toggles TQ telemetry. The savings dashboard only shows meaningful numbers when this is on.

See [[Configuration-Reference]] for full descriptions and defaults.

## Caveats / known limits

- Dashboards are read-only views over the in-memory session pool; they do not retroactively recompute closed sessions.
- The TurboQuant Savings Dashboard distinguishes **estimated** (projection from `bit_width` math) from **actual** (real `fork_handoff_budget` numbers populated by the adapter). Expect estimated rows when fork-handoff hasn't run yet.
- `format_tokens` truncates large numbers (e.g. `1.2K`, `34M`) — mouse over or copy the raw session log if you need the exact figure.
- Color contrast depends on `[tui.theme]`; on the `light` preset, low-contrast styles can wash out — switch presets if numbers are unreadable.

## Related

- [[Feature-TurboQuant-Compression]] — populates the savings dashboard.
- [[Feature-Sessions-and-Pool]] — emits the per-session data shown here.
- [[Configuration-Reference]] — `[budget]`, `[turboquant]`, `[flags]`, `[tui.theme]`.
- [[Keyboard-Shortcuts]] — full key map including dashboard toggles.
