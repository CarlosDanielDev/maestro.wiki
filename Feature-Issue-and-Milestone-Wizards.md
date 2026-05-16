# Issue and Milestone Wizards

## What it is

Two interactive multi-step TUI flows for *creating* well-formed work items without leaving the terminal:

- The **issue wizard** walks you through every required Definition-of-Ready field — Title, Overview, Expected Behavior, Acceptance Criteria, Files to Modify, Test Hints, plus bug-specific Current Behavior and Steps to Reproduce — and posts the result via the active VCS provider (`gh issue create` for GitHub, `az boards work-item create` for Azure DevOps).
- The **milestone wizard** plans a whole milestone (or Azure DevOps iteration) from a one-line goal: it asks the configured agent to propose issues with dependencies, lets you accept, edit, or reject each one, then materialises the accepted plan as a milestone/iteration plus issues with the dependency graph wired up.

> **Wizard label polymorphism (v0.24.0, #470).** Labels adapt to the active VCS provider — GitHub flows say "Milestone", Azure DevOps flows say "Iteration". The adapt-pipeline materializer (#469) routes through the right primitive (milestone vs iteration-path) based on `ProviderKind`. See [[Feature Multi-Provider GitHub and Azure|Feature-Multi-Provider-GitHub-Azure]].

Both wizards write back to GitHub through the same provider abstraction the rest of maestro uses, so issues created here are immediately runnable via [[Feature Issue Browser|Feature-Issue-Browser]].

## When to use it

- You want a new issue that conforms to the project DOR without copying a template by hand.
- You want AI-assisted polishing of a draft you wrote (`Improve`) or a quick sanity review (`AI Review`) before posting.
- You have a milestone goal and want maestro to draft the issue list, dependencies, and titles.
- You want the dependency graph generated automatically rather than wrangling `Blocked By` sections by hand.

## How to use it

Open the issue wizard from the home screen with `n` (new). The flow is a sequence of [`IssueWizardStep`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/issue_wizard/types.rs) values, one focused field per step. The fields you fill match [`FieldId`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/issue_wizard/mod.rs):

| FieldId | Required for Feature | Required for Bug |
| --- | --- | --- |
| `Title` | Yes | Yes |
| `Overview` | Yes | Yes |
| `Expected Behavior` | Yes | Yes |
| `Current Behavior` | — | Yes |
| `Steps to Reproduce` | — | Yes |
| `Acceptance Criteria` | Yes | Yes |
| `Files to Modify` | Yes | Optional |
| `Test Hints` | Yes | Optional |

Step-level keys:

| Key | Action |
| --- | --- |
| `Tab` / `Shift-Tab` | Next / previous field |
| `Shift-Enter` | Newline inside a multi-line field |
| `Enter` | Confirm the step |
| `Ctrl-I` | Run AI Improve on the current draft |
| `Ctrl-R` | Run AI Review for a final critique |
| `Esc` | Cancel and discard |

When you reach `Submit`, maestro renders the payload into the matching `.github/ISSUE_TEMPLATE/*.yml` shape, posts it via `gh issue create`, and returns to the dashboard.

The milestone wizard (open with `N`) starts with a one-line goal. It runs an AI planning pass ([`build_planning_prompt`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/milestone_wizard/ai_planning.rs)) that proposes a list of issues with `blocked_by` indices. You then walk the proposal:

| Key | Action |
| --- | --- |
| `j` / `k` | Move between proposed issues |
| `a` | Accept |
| `r` | Reject |
| `e` | Edit fields inline |
| `Tab` | Cycle between Plan / Preview tabs |
| `Enter` (on Materialize) | Create the milestone and accepted issues |

Materialisation calls [`materialize_plan`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/milestone_wizard/mod.rs); it creates the milestone, then issues in dependency-level order, with each issue's `## Blocked By` section rewritten to the actual numbers GitHub assigned. Pre-existing issues that match by title are reused rather than duplicated, and the result is a [`MilestoneCreationResult`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/screens/milestone_wizard/mod.rs) (`Created` or `Reused`) so the completion screen can report honestly.

## Configuration

`[adapt] milestone_naming` and `[adapt] milestone_template` shape what name the wizard suggests for the new milestone. The provider settings (`[provider]` or the legacy `[github]`) control which repo gets the new issues. See [[Configuration Reference]].

## Caveats / known limits

- AI Improve and AI Review require Claude Code on `PATH`; with no `claude` available the steps are skipped silently.
- The milestone wizard always emits the `## Dependency Graph (Implementation Order)` section in the milestone description — it is non-negotiable per [[Contributing]].
- Reused milestones merge new issues into the existing graph; if pre-existing issues do not declare a `Blocked By` section, materialisation may produce a flat graph rather than the levelled one the wizard planned.
- Field text is plain markdown — paste of fenced code blocks works, but rendered preview is approximate.

## Related

- [[Feature Issue Browser|Feature-Issue-Browser]] — to launch issues you just created.
- [[Feature Milestone Mode and Continuous|Feature-Milestone-Mode-and-Continuous]] — to run the freshly-built milestone.
- [[Contributing]] — DOR and dependency-graph rules the wizard follows.
- [[Configuration Reference]] — `[adapt]`, `[provider]`, `[github]`.
