# Features Index

Maestro is a collection of cooperating capabilities. This page is the hub: each entry links to a dedicated guide that goes deeper into when to use it, how to configure it, and where it lives in the codebase.

## Multi-agent runtime

- [[Multi-Agent Providers]] — pick between Claude (default), Codex, Qwen, OpenCode, Ollama, and MiniMax. Subprocess vs HTTP transport.
- [[Team Orchestration]] — multi-agent teams with five built-in presets, three-tier resolution, L1/L2/L3 scheduler, headless `--yes` for CI.
- [[Template Sync Engine]] — canonical command specs, per-provider rendering, CI drift detection.

## Core orchestration

- [[Sessions and Pool|Feature-Sessions-and-Pool]] — process spawning, queue promotion, worktree isolation, lifecycle.
- [[TUI Dashboard|Feature-TUI-Dashboard]] — the panes, the F-key bar, the activity log, agent-graph view (default-on since v0.26.0).
- [[Home and Landing Screens|Feature-Home-and-Landing-Screens]] — the idle dashboard you see when you launch `maestro` with no args.
- [[Mode System|Feature-Mode-System]] — built-in and custom session modes (orchestrator, vibe, review). Coexists with the newer team presets; see [[Team Orchestration]].

## Issue & milestone workflow

- [[Issue Browser|Feature-Issue-Browser]] — filter, multi-select, and launch sessions for GitHub issues.
- [[Milestone Mode and Continuous|Feature-Milestone-Mode-and-Continuous]] — run an entire milestone end-to-end, with priority and dependency ordering.
- [[Issue and Milestone Wizards|Feature-Issue-and-Milestone-Wizards]] — guided creation flows that enforce the Definition of Ready.
- [[Milestone Health Review|Feature-Milestone-Health-Review]] — sweep open issues and call out staleness, missing DOR, dependency drift.

## Reviewing & shipping

- [[PR Review Automation|Feature-PR-Review-Automation]] — review PRs from inside the TUI, with structured comments.
- [[Bypass Review Mode|Feature-Bypass-Review-Mode]] — opt-in fast-path that auto-applies suggestions. Read the safety warnings.
- [[Completion Gates|Feature-Completion-Gates]] — fmt, clippy, test, or any shell command run before a PR is opened.
- [[Multi-Provider GitHub and Azure|Feature-Multi-Provider-GitHub-Azure]] — same workflows, against either `gh` or `az`.

## Long-running sessions & cost control

- [[Context Overflow and Forking|Feature-Context-Overflow-and-Forking]] — automatic continuation sessions when the context window fills.
- [[TurboQuant Compression|Feature-TurboQuant-Compression]] — experimental KV-cache compression to extend effective context.
- [[Cost and Token Dashboards|Feature-Cost-and-Token-Dashboards]] — visibility into spend and token consumption.

## Tooling & extensibility

- [[Doctor and Preflight|Feature-Doctor-and-Preflight]] — environment validation before sessions burn API credits.
- [[Self-Upgrade|Feature-Self-Upgrade]] — in-app updates with backup and restart confirmation.
- [[Adapt Pipeline|Feature-Adapt-Pipeline]] — milestone-naming and seed-data tooling.
- [[PRD Generation|Feature-PRD-Generation]] — produce a PRD from local sources, GitHub, or Azure DevOps.
- [[Sanitize|Feature-Sanitize]] — codebase hygiene and TODO/FIXME triage.
- [[Notifications Desktop and Slack|Feature-Notifications-Desktop-and-Slack]] — desktop alerts and Slack webhook integration.
- [[Plugin System|Feature-Plugin-System]] — declarative shell-out hooks defined in `maestro.toml`.
- [[Mascot|Feature-Mascot]] — the friendly figure on the home screen, configurable or off.
- [[Settings Screen|Feature-Settings-Screen]] — in-TUI configuration browser.
