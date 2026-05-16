# Maestro

> Multi-agent orchestrator for [Claude Code](https://claude.ai/claude-code), Codex, Qwen, OpenCode, Ollama, and MiniMax — with a Matrix-style terminal control center.

Maestro spawns and monitors multiple AI coding sessions working on the same project simultaneously. It provides real-time visibility into what each agent is doing, how much it's spending, and coordinates their work to prevent conflicts — all from a single TUI dashboard.

<img width="800" alt="Maestro dashboard" src="https://github.com/user-attachments/assets/a8cec4e8-1225-4396-b3b8-0c6d8ff0f5ea" />

## Quick Links

- [[Installation]] — Homebrew, pre-built binaries, building from source
- [[Getting Started]] — your first session in five minutes
- [[CLI Reference]] — every subcommand and flag
- [[Keyboard Shortcuts]] — the F-key bar and per-screen keymaps
- [[Configuration Reference]] — every `maestro.toml` key
- [[Multi-Agent Providers]] — pick between Claude, Codex, Qwen, OpenCode, Ollama, MiniMax
- [[Team Orchestration]] — multi-agent teams, L1/L2/L3 scheduler, built-in presets
- [[Template Sync Engine]] — canonical command specs, drift detection, per-provider rendering
- [[Migration Notes]] — breaking changes v0.16 → v0.28
- [[Features Index]] — one page per major capability
- [[Architecture]] — how the pieces fit together
- [[Contributing]] — dev setup, conventions, the TDD loop
- [[FAQ and Troubleshooting]] — when things misbehave

## What Maestro gives you

- **Multi-agent runtime** — Claude (default), Codex, Qwen, OpenCode as subprocess providers; Ollama and MiniMax as HTTP providers. Pick per-session with `--agent <id>` or set `[agents].default`.
- **Team orchestration** — compose multi-agent teams from built-in presets (`default-coder`, `default-researcher`, `default-triager`, `default-reviewer`, `default-docs`) or write your own. Three-tier resolution (built-in → user → project). L1/L2/L3 scheduler runs them under one umbrella.
- **Single-session TUI** — spawn an agent session and watch it work in real-time, with live parsing for tool calls, messages, and costs.
- **Multi-session pool** — run up to N concurrent sessions with automatic queue promotion and worktree isolation.
- **GitHub & Azure DevOps integration** — fetch issues, set labels, open PRs, watch CI. Provider auto-detected from the git remote. AzDO is stable as of v0.24.0.
- **Milestone & continuous mode** — `maestro run --milestone <name> -C` advances through every ready issue without manual intervention.
- **Completion gates** — fmt, clippy, test (or any custom command) run after a session finishes; required failures block the PR.
- **Cost & token dashboards** — per-session and total spend, plus token-savings views when TurboQuant compression is on.
- **Template sync engine** — canonical command specs in `.maestro/templates/`, rendered per-provider via `maestro sync-templates`. SHA-256 lockfile + CI drift check (v0.28.0).
- **Agent graph view** — default-on dependency visualization with live activity (v0.26.0).
- **Self-upgrade** — async version check on startup; `[u]` downloads, backs up, and reinstalls.
- **Rich, opinionated UX** — DOS-style F-key bar, ASCII icons, mascot, dependency graph view, fullscreen activity log.

## Current Version

This wiki tracks Maestro **v0.28.0** and later. If something here conflicts with the running binary, the binary is canonical — please open an issue.

For migrating from older versions, see [[Migration Notes]].

## License & Links

Maestro is MIT-licensed. Source: [github.com/CarlosDanielDev/maestro](https://github.com/CarlosDanielDev/maestro). Releases: [GitHub Releases](https://github.com/CarlosDanielDev/maestro/releases). Issues: [Issue tracker](https://github.com/CarlosDanielDev/maestro/issues).
