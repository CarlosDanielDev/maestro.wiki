# Adapt Pipeline

## What it is

`maestro adapt` onboards an existing project to the Maestro workflow: it scans the codebase, builds a structured profile, plans a milestone breakdown, and (unless told otherwise) materializes the plan as GitHub issues with proper dependency wiring. The pipeline is implemented in [src/adapt/](https://github.com/CarlosDanielDev/maestro/tree/main/src/adapt) and dispatched by the CLI variant defined in [src/cli.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/cli.rs#L161-L186).

The pipeline runs in phases:

1. **Scanner** ([scanner.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/scanner.rs)) — walks the project, identifies manifest files, entry points, and module structure.
2. **Analyzer** ([analyzer.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/analyzer.rs)) — uses Claude to produce a `ProjectProfile` with surface-area and risk notes.
3. **Planner** ([planner.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/planner.rs)) — turns the profile + a PRD into a milestone/issue breakdown with `Blocked By` graphs.
4. **Materializer** ([materializer.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/adapt/materializer.rs)) — creates milestones, issues, and labels via the configured provider.

## When to use it

- You have an existing project and want a Maestro-shaped backlog (milestones with dependency graphs, ready-labeled issues) without hand-authoring 30 issues.
- You want to dry-run an onboarding before committing — `--dry-run` and `--no-issues` exist for that.
- You want a JSON dump of the project profile for inspection or for piping into other tools — `--scan-only` produces it.

## How to use it

**Onboard the current directory and create issues:**

```
maestro adapt
```

**Preview the plan without creating issues:**

```
maestro adapt --dry-run
```

**Plan but skip issue creation:**

```
maestro adapt --no-issues
```

**Just scan the project and print the profile JSON:**

```
maestro adapt --scan-only > project-profile.json
```

**Choose where the PRD comes from:** `--source local` (default), `github`, `azure-devops`, or `both`. Combined with `[provider]` in [[Configuration-Reference]], this lets you use a GitHub Issue or an Azure DevOps work item as the input PRD.

**Pick a model:** `--model sonnet|opus|...`. Falls back to the configured default.

The PRD source enum is shared with `maestro prd` — see [[Feature-PRD-Generation]] for details.

## Configuration

`[adapt]` keys (documented in [[Configuration-Reference]]):

- `milestone_naming` — how generated milestones are titled (e.g. `standard`, `ai`, `custom`).
- `milestone_template` — template string for custom naming.

Provider configuration ([provider] in `maestro.toml`) determines whether issues are created against GitHub or Azure DevOps; the materializer reads it.

## Caveats / known limits

- The materializer does network writes — always `--dry-run` first against a real repo to verify scope.
- Claude analysis costs real tokens; large monorepos can run up budget, particularly during the analyzer phase.
- The dependency graph is only as good as the planner's output; review the generated issues before kicking off `maestro run --milestone`.
- Adapt does not edit your source code — it only writes metadata (milestones, issues, labels) to your provider.
- If the PRD source is `local` and no PRD exists, run [[Feature-PRD-Generation]] first.

## Related

- [[Feature-PRD-Generation]] — produce a PRD from project analysis to feed adapt.
- [[Feature-Multi-Provider-GitHub-Azure]] — provider selection for the materializer.
- [[Feature-Sessions-and-Pool]] — once issues are materialized, run them with `maestro run --milestone`.
- [[Configuration-Reference]] — `[adapt]` and `[provider]` sections.
- [[CLI-Reference]] — full flag table for `maestro adapt`.
