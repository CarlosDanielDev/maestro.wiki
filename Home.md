# Maestro

> Multi-session [Claude Code](https://claude.ai/claude-code) orchestrator with a Matrix-style terminal control center.

Maestro spawns and monitors multiple Claude Code sessions working on the same project simultaneously. It provides real-time visibility into what each agent is doing, how much it's spending, and coordinates their work to prevent conflicts — all from a single TUI dashboard.

<img width="800" alt="Maestro dashboard" src="https://github.com/user-attachments/assets/a8cec4e8-1225-4396-b3b8-0c6d8ff0f5ea" />

## Quick Links

- [[Installation]] — Homebrew, pre-built binaries, building from source
- [[Getting Started]] — your first session in five minutes
- [[CLI Reference]] — every subcommand and flag
- [[Keyboard Shortcuts]] — the F-key bar and per-screen keymaps
- [[Configuration Reference]] — every `maestro.toml` key
- [[Features Index]] — one page per major capability
- [[Architecture]] — how the pieces fit together
- [[Contributing]] — dev setup, conventions, the TDD loop
- [[FAQ and Troubleshooting]] — when things misbehave

## What Maestro gives you

- **Single-session TUI** — spawn a Claude Code session and watch it work in real-time, with live `stream-json` parsing for tool calls, messages, and costs.
- **Multi-session pool** — run up to N concurrent sessions with automatic queue promotion and worktree isolation.
- **GitHub & Azure DevOps integration** — fetch issues, set labels, open PRs, watch CI. Provider is auto-detected from the git remote.
- **Milestone & continuous mode** — `maestro run --milestone <name> -C` advances through every ready issue without manual intervention.
- **Completion gates** — fmt, clippy, test (or any custom command) run after a session finishes; required failures block the PR.
- **Cost & token dashboards** — per-session and total spend, plus token-savings views when TurboQuant compression is on.
- **Self-upgrade** — async version check on startup; `[u]` downloads, backs up, and reinstalls.
- **Rich, opinionated UX** — DOS-style F-key bar, ASCII icons, mascot, dependency graph view, fullscreen activity log.

## Documented for v0.16.1+

This wiki targets Maestro **v0.16.1** and later. If something in the wiki conflicts with the running binary, the binary is canonical — please open an issue.

## License & Links

Maestro is MIT-licensed. Source: [github.com/CarlosDanielDev/maestro](https://github.com/CarlosDanielDev/maestro). Releases: [GitHub Releases](https://github.com/CarlosDanielDev/maestro/releases). Issues: [Issue tracker](https://github.com/CarlosDanielDev/maestro/issues).
