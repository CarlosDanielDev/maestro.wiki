# Team Orchestration

> Multi-agent teams — implementer + reviewer + docs running under one roof. Built-in presets, three-tier resolution, headless `--yes` for CI.

Maestro **v0.26.0** added a coordination layer above sessions. Instead of running one solo agent against an issue, you can run a **team preset** that binds multiple roles (implementer, reviewer, docs, triager) to a coordination **primitive** (pipeline, single-pass, fan-out, verdict-only).

This page is the **narrative**. For the reference (schema, every CLI flag, troubleshooting), see [`docs/teams/`](https://github.com/CarlosDanielDev/maestro/tree/main/docs/teams) and especially the [cookbook](https://github.com/CarlosDanielDev/maestro/tree/main/docs/teams/cookbook).

## Solo session vs. team

| | Solo session (`maestro run`) | Team (`maestro team launch`) |
|---|---|---|
| Agents | 1 | 2 — 5+ in cooperating roles |
| Cost ceiling | low | higher (more turns) |
| Best for | small bug fixes, exploratory chat | features needing implement + review + docs together |
| TUI | session pane | team wizard + agent graph |

**Rule of thumb:** if you would normally chain "fix it → review it → update docs" by hand, a team preset does it in one launch.

## The five built-ins

| Preset | Primitive | Roles | Use when |
|---|---|---|---|
| `default-coder` | pipeline | implementer → reviewer → docs | implementing a feature or bugfix end-to-end |
| `default-researcher` | verdict-only | implementer + reviewer | scoping work or producing a recommendation without code changes |
| `default-triager` | verdict-only | triager | classifying ideas in the inbox before they earn DOR |
| `default-reviewer` | single-pass | reviewer | one-shot review against an existing PR or branch |
| `default-docs` | single-pass | docs | refreshing documentation without touching code |

All five default to `claude` for every role. Override per-role to mix providers:

```bash
maestro team new cheap-coder --extends default-coder --implementer opencode --docs ollama
```

That writes `~/.config/maestro/maestro/teams/cheap-coder.toml` and leaves the built-in untouched.

## Three-tier resolution

Presets resolve from three layers; the highest layer that defines a name wins.

| Tier | Location | Purpose |
|---|---|---|
| **built-in** | embedded in the binary | ships with maestro; users never edit |
| **user** | `~/.config/maestro/maestro/teams/` | personal presets shared across projects |
| **project** | `<repo>/.maestro/teams/` | per-repo overrides; checked into source control |

Use `extends = "<parent>"` in TOML to inherit. Override merges leaf-over-root.

## L1 / L2 / L3 scheduler

Under the hood, three coordination tiers run a team:

- **L1 — subagent dispatch.** A single role's turn. Costs and tokens are accounted at this level.
- **L2 — per-issue orchestrator.** Walks the primitive (pipeline / single-pass / fan-out / verdict-only) for one issue. Holds primitive state machines.
- **L3 — cross-issue scheduler.** Promotes work across the queue. When you run `team launch` against a milestone with many issues, L3 is the layer that drives them in dependency order.

Plumbing details: see [`docs/superpowers/specs/2026-05-05-orchestration-wizard-design.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/superpowers/specs/2026-05-05-orchestration-wizard-design.md).

## CLI surface

| Command | Purpose |
|---|---|
| `maestro team list` | list all resolved teams across the three tiers |
| `maestro team list --json` | machine-readable form for scripts |
| `maestro team new <name> --extends <parent> [--implementer …] [--reviewer …] [--docs …] [--tier user\|project]` | create a new preset |
| `maestro team explain <name>` | show resolved bindings (primitive, agent per role, mode, fallback) |
| `maestro team manage --list` | list user-tier presets with on-disk paths |
| `maestro team launch <preset> --issue N --yes` | headless run, exits non-zero on any issue failure |

The TUI also has a **team launch wizard** (compose / launch / manage). See [[Keyboard Shortcuts]] for the entry key.

## Quick start

```bash
# Inspect the built-ins
maestro team list

# Run the default coder pipeline against issue #42, headless
maestro team launch default-coder --issue 42 --yes

# Customize: cheaper implementer
maestro team new my-coder --extends default-coder --implementer ollama
maestro team explain my-coder
maestro team launch my-coder --issue 42 --yes
```

## v1 scope notes

These are deferred to a future release (see [ROADMAP.md](https://github.com/CarlosDanielDev/maestro/blob/main/ROADMAP.md)):

- **Versioned `extends`** (`extends = "default-coder@v1"`) — today, breaking changes to built-ins are documented in CHANGELOG only.
- **Migration `assist`** — auto-convert legacy `[modes.*]` configs into team presets.
- **Real-time team coordination** — subagents talking to each other mid-run. Today each role runs independently.

## See also

- [[Multi-Agent Providers]] — pick which provider runs each role.
- [[Configuration Reference]] — `[agents]` and team preset paths.
- [`docs/teams/cookbook/`](https://github.com/CarlosDanielDev/maestro/tree/main/docs/teams/cookbook) — five-part walkthrough with validated TOML fixtures.
