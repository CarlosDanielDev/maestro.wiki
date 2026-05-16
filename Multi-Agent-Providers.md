# Multi-Agent Providers

> Pick the right AI runtime for the job. Six providers ship in-box; switch per-session or set a default.

Maestro used to be Claude-only. As of **v0.25.0** it speaks to six AI providers through a single `AgentProvider` trait, so the rest of Maestro (sessions, gates, costs, TUI) treats them identically.

This page is the **narrative**: which provider fits which job, what trade-offs to expect, and how to pick. For the **reference** (every config key, every flag), see the per-provider docs:

- [`docs/agents/mod.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/mod.md) — provider catalog overview
- [`docs/agents/claude.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/claude.md)
- [`docs/agents/codex.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/codex.md)
- [`docs/agents/qwen.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/qwen.md)
- [`docs/agents/opencode.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/opencode.md)
- [`docs/agents/ollama.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/ollama.md)
- [`docs/agents/minimax.md`](https://github.com/CarlosDanielDev/maestro/blob/main/docs/agents/minimax.md)

## Two transports

Providers split into two transport classes:

- **Subprocess providers** launch a local CLI and parse its streaming output.
  Includes Claude, Codex, Qwen, OpenCode. Configure `command`, never `base_url`.
- **HTTP providers** call an OpenAI-compatible HTTP API directly.
  Includes Ollama (local) and MiniMax (cloud). Configure `base_url`, never `command`.

HTTP providers don't go through a CLI, so they can't rely on the Claude CLI's built-in template-injection mechanism. Maestro handles this for you: when a session originates from a `DirectUser` request and carries an `active_command`, the pool injects the pre-rendered template body before TurboQuant compaction. See [[Template Sync Engine]] for the rendering pipeline.

## Which provider should I pick?

| Want… | Pick | Why |
|------|------|-----|
| Strongest reasoning, default everywhere | **Claude** | Highest-quality coding output; trade-off is paid API. |
| OpenAI-style flows, GPT-5 line | **Codex** | OpenAI's Codex CLI; choose when you want OpenAI behaviour as primary. |
| Alibaba ecosystem / Chinese-language tasks | **Qwen** | Direct Qwen CLI integration. |
| Many backends behind one CLI | **OpenCode** | Single CLI that fronts 75+ models — useful for routing experiments. |
| Free, local, air-gapped runs | **Ollama** | HTTP to a local `ollama serve`. Pair with a small model (`llama3.1:8b`, `qwen2.5-coder:7b`) for cheap exploratory work. |
| Cheap hosted models for bulk fan-out | **MiniMax** | HTTP cloud; useful for cost-sensitive research/triage tiers in a team. |

The pattern most teams settle on:

- **Default = Claude** for the primary coder.
- **Ollama or MiniMax** as cheap workers in a team (see [[Team Orchestration]] — researcher, triager, docs presets fit cheap providers well).
- **Codex / Qwen / OpenCode** when you need a specific model family.

## Selecting a provider

### One-off
```bash
maestro run --agent ollama --milestone "Quick Triage"
```

### Project default
```toml
# maestro.toml
[agents]
default = "claude"

[agents.claude]
kind = "claude"
enabled = true
command = "claude"
model = "opus"
```

### Multi-provider config

You can configure every provider you have credentials for and pick per-session:

```toml
[agents]
default = "claude"

[agents.claude]
kind = "claude"
enabled = true
command = "claude"
model = "opus"

[agents.codex]
kind = "codex"
enabled = true
command = "codex"

[agents.ollama]
kind = "ollama"
enabled = true
base_url = "http://localhost:11434"
model = "qwen2.5-coder:7b"

[agents.minimax]
kind = "minimax"
enabled = true
base_url = "https://api.minimax.io/v1"
model = "MiniMax-M1"
api_key_env = "MINIMAX_API_KEY"
```

## Health checks

```bash
maestro doctor
```

`doctor` validates every enabled provider — CLI on `PATH` for subprocess, HTTP reachability + auth for HTTP. See [[Feature Doctor and Preflight|Feature-Doctor-and-Preflight]] for the surrounding checks.

## See also

- [[Team Orchestration]] — assign different providers to different roles in a team.
- [[Configuration Reference]] — the `[agents]` table in full.
- [[CLI Reference]] — `--agent` flag and where it applies.
