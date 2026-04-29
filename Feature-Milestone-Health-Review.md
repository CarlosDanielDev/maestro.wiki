# Feature: Milestone Health Review

## What it is

**Milestone Health Review** is a TUI wizard that audits an existing milestone for two kinds of drift: per-issue **Definition-of-Ready (DOR)** failures, and **dependency-graph coherence** problems in the milestone description. It is read-only by default — analysis runs first, a diff/patch is proposed, and a single confirmation gate must be cleared before any GitHub write. The wizard is the visible front-end for the analysis primitives in [`src/milestone_health/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/milestone_health/mod.rs).

Source: [`src/milestone_health/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/milestone_health/mod.rs) (analysis layer — `dor.rs`, `graph.rs`, `patch.rs`, `report.rs`, `types.rs`) and [`src/tui/screens/milestone_health/`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/milestone_health/mod.rs) (TUI wizard — `state.rs`, `draw.rs`, `format.rs`, `diff.rs`).

## When to use it

- You inherited a milestone with mixed-quality issues and want to know which need DOR remediation before maestro's gatekeeper will accept them.
- You suspect the milestone's `## Dependency Graph` block has rotted (issues closed but not marked ✅, levels miswired, a circular dependency, an issue missing entirely, or a reference to an unrelated issue).
- You want a deterministic patch — same input → same output — for a milestone description before opening a PR or `gh api PATCH` call.
- You're standardizing a backlog and want to batch-audit several milestones in sequence.

## How to use it

**Launch the wizard** from the dashboard or via the milestone overview screen. The flow is:

1. **Select a milestone** — fetched via `FetchMilestones`; pick from the list.
2. **Loading** — the wizard pulls every issue assigned to the milestone, then runs the DOR check and graph analysis in parallel.
3. **Report** — view per-issue missing DOR fields (e.g. `Section("## Acceptance Criteria")`, `WeakBlockedBy`) and milestone-level graph anomalies.
4. **Patch preview** — see the proposed milestone description rewrite as a diff.
5. **Confirm** — explicit confirmation gate; declining backs out without writing anything. Accepting calls `gh api repos/<owner>/<repo>/milestones/<n> -X PATCH`.

**Anomaly types detected** (from [`src/milestone_health/types.rs::GraphAnomaly`](https://github.com/CarlosDanielDev/maestro/blob/main/src/milestone_health/types.rs)):

| Anomaly | Meaning |
|---------|---------|
| `MissingDependencyGraphSection` | The milestone description has no `## Dependency Graph` block |
| `MissingSequenceLine` | The graph block lacks the `Sequence:` summary line |
| `CircularDependency` | An issue cycle exists in the parsed levels |
| `CrossMilestoneBlockedBy` | An issue's `## Blocked By` references an issue outside this milestone |
| `WrongLevelAssignment` | An issue is at a level inconsistent with its blockers |
| `IssueMissingFromGraph` | An issue belongs to the milestone but isn't listed in the graph |
| `GraphReferencesUnknownIssue` | The graph names an issue that doesn't belong to this milestone |

**DOR missing-field types** ([`MissingField`](https://github.com/CarlosDanielDev/maestro/blob/main/src/milestone_health/types.rs)):

- `Section(name)` — a required H2 heading is absent.
- `WeakAcceptanceCriteria` — present but lacks `- [ ]` checklist items.
- `WeakBlockedBy` — present but does not contain `- None` or `- #NNN` entries.

## Configuration

The wizard has no dedicated `[section]` in `maestro.toml`; it uses the same provider settings (`[github]` / `[provider]`) as the rest of maestro for fetching milestones and issues. See [[Configuration-Reference]].

## Caveats / known limits

- The wizard writes only the milestone **description** — it does not modify individual issue bodies. If the DOR report flags `WeakBlockedBy` on issue #N, you must edit that issue separately (or use the gatekeeper's auto-remediation flow during `/implement`).
- The graph analyzer assumes the milestone description follows the project's canonical format (`## Dependency Graph (Implementation Order)` with `Level N — ...` headings and a final `Sequence:` line). Non-conforming descriptions are reported as `MissingDependencyGraphSection` even when ad-hoc structure exists.
- DOR uses the issue-template heading set baked into the analyzer. If your repo has customized the templates, missing fields detected here may be false positives — re-run after aligning templates.
- The patch generator is deterministic per input but its formatting may differ from a hand-written description. Review the diff before confirming.

## Related

- [[Architecture]] — where the milestone-health primitives sit relative to the provider layer.
- [[Feature-Issue-and-Milestone-Wizards]] — the milestone-creation wizard that produces conforming descriptions in the first place.
- [[Configuration-Reference]] — `[github]` / `[provider]` settings used to fetch issues.
