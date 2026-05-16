# Configuration Reference

Maestro is configured through a single file at the project root: `maestro.toml`. (Maestro will also load `.maestro/config.toml` as a fallback.) The schema below documents every key the parser understands, with types, defaults, and a working example for each section.

The canonical schema lives in [`src/config.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/config.rs). Whenever this page disagrees with that file, the file wins — please open an issue.

> Quick links: [[Architecture]] · [[Getting-Started|Getting Started]] · [[CLI-Reference|CLI Reference]] · [[Features-Index|Features Index]] · [[Multi-Agent Providers]] · [[Team Orchestration]] · [[Migration Notes]]

---

## What's new since v0.16

A few sections were added or changed materially between v0.16 and v0.28; this page documents the full schema, but if you only want the delta:

- **`[agents]`** — new in v0.25.0. Replaces the implicit "Claude only" assumption with explicit per-provider configuration. Subprocess (`claude`, `codex`, `qwen`, `opencode`) and HTTP (`ollama`, `minimax`) variants. See [[Multi-Agent Providers]] for the picker.
- **`views.agent_graph_enabled`** — flipped to `true` by default in v0.26.0. A startup migration backfills the key into older files. Toggle with `[g]` at runtime.
- **`experimental.azure_devops`** — retired in v0.24.0. Stable by default; any legacy `[experimental] azure_devops = true` is harmless and can be deleted.
- **`MaestroState.version`** — new explicit `version: u32` field in `maestro-state.json`. Legacy files (no `version` key) auto-migrate to `0` then `1` on first load — structural no-op, no manual action.
- **Team preset paths** — `~/.config/maestro/maestro/teams/` (user tier) and `<repo>/.maestro/teams/` (project tier). See [[Team Orchestration]].

See [[Migration Notes]] for the full migration cheat sheet.

---

## File location and discovery

When a maestro command starts, it looks for the first of:

1. `./maestro.toml`
2. `./.maestro/config.toml`

If neither exists, Maestro exits with a hint to run `maestro init`. The Settings screen (`Ctrl+s`) writes back to whichever file the active config was loaded from.

Run `maestro init` once per project to generate a stack-aware default; run `maestro init --reset` later to merge in any new keys without overwriting your edits (see [`src/init/merge.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/init/merge.rs)).

---

## `[project]`

Identifies the project Maestro is operating on and records the language stack `maestro init` detected.

| Key | Type | Default | Description |
|---|---|---|---|
| `repo` | string | `""` | `owner/name` slug. Used to build PR/issue URLs and pass to `gh`/`az`. |
| `base_branch` | string | `"main"` | Branch new feature branches are cut from. |
| `language` | string? | unset | Primary language id detected by `maestro init` (`"rust"`, `"node"`, `"python"`, `"go"`). |
| `languages` | array&lt;string&gt;? | unset | All detected language ids when the project is polyglot. |
| `build_command` | string? | unset | Stack-appropriate build command (e.g. `cargo build`, `npm run build`). |
| `test_command` | string? | unset | Stack-appropriate test command. |
| `run_command` | string? | unset | Stack-appropriate run command. |

```toml
[project]
repo = "CarlosDanielDev/maestro"
base_branch = "main"
```

Cross-reference: [[Feature-Doctor-and-Preflight]] uses these to inform the preflight check; [[Getting-Started|Getting Started]] explains the `maestro init` flow that fills them in.

---

## `[sessions]`

Top-level session pool and Claude-CLI invocation policy.

| Key | Type | Default | Description |
|---|---|---|---|
| `max_concurrent` | integer | `3` | Maximum parallel Claude sessions. |
| `stall_timeout_secs` | integer | `300` | Kill sessions that produce no output for this many seconds. |
| `default_model` | string | `"opus"` | Default Claude model alias passed to `claude --model`. |
| `default_mode` | string | `"orchestrator"` | Default mode (see `[modes]` below). |
| `permission_mode` | string | `"default"` | Permission mode handed to the Claude CLI. Valid values: `"default"`, `"acceptEdits"`, `"bypassPermissions"`, `"dontAsk"`, `"plan"`, `"auto"`. **Security note:** `"bypassPermissions"` lets Claude execute every tool without prompting — use only on trusted projects. |
| `allowed_tools` | array&lt;string&gt; | `[]` | Whitelist passed to the Claude CLI. Empty array means all tools allowed. |
| `max_retries` | integer | `2` | Max retries for failed/stalled sessions. |
| `retry_cooldown_secs` | integer | `60` | Seconds between retries. |
| `max_prompt_history` | integer | `100` | Prompt history retained for the prompt input recall buffer. |
| `guardrail_prompt` | string? | auto-detected | Custom guardrail prompt appended to every session's system prompt. When unset, Maestro auto-picks one based on the detected language. |

> **Safety note for `permission_mode`:** the value below uses `"default"` (Claude prompts before edits). The shipped repo `maestro.toml` opts into `"bypassPermissions"` because every session runs in an isolated git worktree — copying that into a non-worktreed setup is dangerous. See [[Feature-Bypass-Review-Mode]] before changing this key.

```toml
[sessions]
max_concurrent = 4
stall_timeout_secs = 300
default_model = "opus"
default_mode = "orchestrator"
permission_mode = "default"
allowed_tools = []
max_retries = 2
retry_cooldown_secs = 60
max_prompt_history = 100
```

Cross-references: [[Feature-Sessions-and-Pool]], [[Feature-Bypass-Review-Mode]] (for `permission_mode = "bypassPermissions"`).

---

## `[sessions.hollow_retry]`

Controls retry behaviour for "hollow completions" — sessions that finish successfully but produced no useful output (introduced in #275).

| Key | Type | Default | Description |
|---|---|---|---|
| `policy` | enum | `"intent-aware"` | `"always"` (retry regardless of intent), `"intent-aware"` (retry work sessions, skip consultation), or `"never"`. |
| `work_max_retries` | integer | `2` | Retries for work-intent sessions. |
| `consultation_max_retries` | integer | `0` | Retries for consultation-intent sessions. |

**Deprecation notice:** the legacy flat `sessions.hollow_max_retries = N` key is still accepted (it maps to `intent-aware` with `work_max_retries = N`, `consultation_max_retries = 0`) but emits a one-shot warning at boot. Migrate to the structured section.

```toml
[sessions.hollow_retry]
policy = "intent-aware"
work_max_retries = 1
consultation_max_retries = 0
```

---

## `[sessions.context_overflow]`

Policy for detecting Claude context-window pressure and auto-forking.

| Key | Type | Default | Description |
|---|---|---|---|
| `overflow_threshold_pct` | integer (0-100) | `70` | Percent of context window at which auto-fork triggers. |
| `auto_fork` | bool | `true` | Master switch — set `false` to disable auto-forking. |
| `commit_prompt_pct` | integer (0-100) | `50` | Percent at which the session is prompted to commit progress before forking. |
| `max_fork_depth` | integer | `5` | Maximum length of a fork chain. Prevents runaway continuation loops. |

```toml
[sessions.context_overflow]
overflow_threshold_pct = 70
auto_fork = true
commit_prompt_pct = 50
max_fork_depth = 5
```

Cross-reference: [[Feature-Context-Overflow-and-Forking]].

---

## `[sessions.conflict]`

Real-time file-claim conflict policy. When two sessions try to edit the same file, this section decides what happens.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch. |
| `policy` | enum | `"warn"` | `"warn"` (log only), `"pause"` (SIGSTOP the offender), or `"kill"` (terminate the offender). |

```toml
[sessions.conflict]
enabled = true
policy = "warn"
```

---

## `[sessions.completion_gates]`

Configurable shell-command gates that run after each session finishes, before PR creation. A required gate that fails transitions the session to `NEEDS_REVIEW` and blocks PR creation; optional gates only log.

Each gate is one entry in the `[[sessions.completion_gates.commands]]` array of tables.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch for the entire pipeline. |
| `commands` | array&lt;table&gt; | `[]` | Ordered list of gates. |

Each `[[sessions.completion_gates.commands]]` entry:

| Key | Type | Default | Description |
|---|---|---|---|
| `name` | string | required | Display name shown in the activity log (e.g. `"fmt"`, `"clippy"`). |
| `run` | string | required | Shell command. Exit code 0 = pass. |
| `required` | bool | `true` | If `true`, failure blocks PR creation and flips the session to `NEEDS_REVIEW`. |

```toml
[sessions.completion_gates]
enabled = true

[[sessions.completion_gates.commands]]
name = "fmt"
run = "cargo fmt --check"
required = true

[[sessions.completion_gates.commands]]
name = "clippy"
run = "cargo clippy -- -D warnings"
required = true

[[sessions.completion_gates.commands]]
name = "test"
run = "cargo test"
required = true
```

Cross-reference: [[Feature-Completion-Gates]].

---

## `[budget]`

Spending caps and the alert threshold for the live cost strip.

| Key | Type | Default | Description |
|---|---|---|---|
| `per_session_usd` | float | `5.0` | Hard cap per session. Sessions exceeding this transition to `ERRORED`. |
| `total_usd` | float | `50.0` | Hard cap across all sessions in a single dashboard run. |
| `alert_threshold_pct` | integer | `80` | Percent of `total_usd` at which the cost strip turns amber. |

```toml
[budget]
per_session_usd = 5.0
total_usd = 50.0
alert_threshold_pct = 80
```

---

## `[github]`

GitHub-specific issue queue and PR settings. **Note:** when `[provider] kind = "github"`, the keys in `[provider]` take precedence over their counterparts here. Most users should set `[provider]` and ignore `[github]` going forward — it remains for backwards compatibility.

| Key | Type | Default | Description |
|---|---|---|---|
| `issue_filter_labels` | array&lt;string&gt; | `["maestro:ready"]` | Labels an issue must carry to be eligible for the queue. |
| `auto_pr` | bool | `true` | Create a PR automatically when a session completes. |
| `cache_ttl_secs` | integer | `300` | TTL for cached `gh issue list` responses. |
| `auto_merge` | bool | `false` | Auto-merge the PR after gates pass. |
| `merge_method` | enum | `"squash"` | One of `"merge"`, `"squash"`, `"rebase"`. |

```toml
[github]
issue_filter_labels = ["maestro:ready"]
auto_pr = true
cache_ttl_secs = 300
auto_merge = false
merge_method = "merge"
```

Cross-reference: [[Feature-Multi-Provider-GitHub-Azure]].

---

## `[provider]`

Provider-agnostic configuration. When set, this overrides matching keys in `[github]`.

| Key | Type | Default | Description |
|---|---|---|---|
| `kind` | enum | `"github"` | `"github"` or `"azure_devops"`. Maestro auto-detects from the git remote when unset. |
| `issue_filter_labels` | array&lt;string&gt; | `["maestro:ready"]` | Same semantic as `[github]`. |
| `auto_pr` | bool | `true` | Same as `[github]`. |
| `auto_merge` | bool | `false` | Same as `[github]`. |
| `merge_method` | enum | `"squash"` | Same as `[github]`. |
| `cache_ttl_secs` | integer | `300` | Same as `[github]`. |
| `organization` | string? | unset | Azure DevOps org URL, e.g. `https://dev.azure.com/MyOrg`. Required when `kind = "azure_devops"`. |
| `az_project` | string? | unset | Azure DevOps project name. Required when `kind = "azure_devops"`. |

```toml
[provider]
kind = "github"
issue_filter_labels = ["maestro:ready"]
auto_pr = true
auto_merge = false
merge_method = "squash"
cache_ttl_secs = 300
```

---

## `[notifications]`

Desktop and Slack notifications.

| Key | Type | Default | Description |
|---|---|---|---|
| `desktop` | bool | `true` | Native macOS/Linux desktop notifications. |
| `slack` | bool | `false` | Master switch for Slack delivery. |
| `slack_webhook_url` | string? | unset | Required when `slack = true`. **Treat as a credential** — do not commit a real value to version control; gitignore your `maestro.toml` or template the URL via shell env. |
| `slack_rate_limit_per_min` | integer | `10` | Soft cap on Slack messages/minute. |

```toml
[notifications]
desktop = true
slack = false
slack_rate_limit_per_min = 10
```

Cross-reference: [[Feature-Notifications-Desktop-and-Slack]].

---

## `[models.routing]`

Route issues to specific Claude models based on label patterns. Keys are label patterns; values are model aliases. First match wins.

```toml
[models.routing]
"priority:P0" = "opus"
"type:docs"   = "haiku"
```

Default: empty map (every session uses `[sessions] default_model`). The `model_routing` feature flag (see `[flags]` below) must also be enabled.

---

## `[gates]`

Top-level gate runner — separate from `[sessions.completion_gates]`. These are CI-aware gates: Maestro polls CI after PR creation and may auto-open fix sessions.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch. |
| `test_command` | string | `"cargo test"` | Default test command. |
| `ci_poll_interval_secs` | integer | `30` | Polling cadence for CI status. |
| `ci_max_wait_secs` | integer | `1800` | Maximum wait (30 min default) before giving up on a CI run. |

```toml
[gates]
enabled = true
test_command = "cargo test"
ci_poll_interval_secs = 30
ci_max_wait_secs = 1800
```

### `[gates.ci_auto_fix]`

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch — also gated by the `ci_auto_fix` feature flag. |
| `max_retries` | integer | `3` | Maximum number of fix attempts per PR. |

```toml
[gates.ci_auto_fix]
enabled = true
max_retries = 3
```

---

## `[review]`

Automated code review dispatched after PR creation.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `false` | Master switch. |
| `command` | string | `gh pr review {pr_number} --comment --body 'Automated review by Maestro'` | Template used when `reviewers` is empty. Variables: `{pr_number}`, `{branch}`. |
| `reviewers` | array&lt;table&gt; | `[]` | Multi-reviewer council; when non-empty, overrides `command`. |

Each `reviewers` entry:

| Key | Type | Default | Description |
|---|---|---|---|
| `name` | string | required | Display name (e.g. `"security"`, `"perf"`). |
| `command` | string | required | Shell command to invoke the reviewer. |
| `required` | bool | `false` | A required reviewer that fails blocks merge. |

```toml
[review]
enabled = true
command = "gh pr review {pr_number} --comment --body 'Automated review by Maestro'"
reviewers = []
```

Cross-reference: [[Feature-PR-Review-Automation]].

---

## `[concurrency]`

Caps for "heavy" tasks (e.g. issues that need full CI runs).

| Key | Type | Default | Description |
|---|---|---|---|
| `heavy_task_labels` | array&lt;string&gt; | `[]` | Issue labels that mark a task as heavy. |
| `heavy_task_limit` | integer | `2` | Max heavy tasks running concurrently. |

```toml
[concurrency]
heavy_task_labels = []
heavy_task_limit = 3
```

---

## `[monitoring]`

| Key | Type | Default | Description |
|---|---|---|---|
| `work_tick_interval_secs` | integer | `10` | How often the work assigner promotes a queued issue to a session. |

```toml
[monitoring]
work_tick_interval_secs = 10
```

---

## `[modes]`

Named mode definitions. Each mode bundles a system-prompt fragment, an optional tool whitelist, and an optional permission-mode override. The default file ships with an empty table — Maestro provides three built-in modes (`orchestrator`, `vibe`, `review`) defined in [`src/modes/mod.rs::builtin_modes`](https://github.com/CarlosDanielDev/maestro/blob/main/src/modes/mod.rs); user-defined modes here add to or override the built-ins.

Each entry is `[modes.<name>]`:

| Key | Type | Default | Description |
|---|---|---|---|
| `system_prompt` | string | `""` | Prompt fragment merged into the session's system prompt. |
| `allowed_tools` | array&lt;string&gt; | `[]` | Tool whitelist. Empty = all tools. |
| `permission_mode` | string? | unset | Per-mode permission override. |

```toml
[modes]

[modes.audit]
system_prompt = "You are a read-only auditor. Do not write or edit files."
allowed_tools = ["Read", "Grep", "Glob", "Bash"]
permission_mode = "plan"
```

Cross-reference: [[Feature-Mode-System]].

---

## `[tui]`

TUI top-level toggles.

| Key | Type | Default | Description |
|---|---|---|---|
| `ascii_icons` | bool | `false` | Force plain-ASCII icons (no Nerd-Font glyphs). |
| `show_mascot` | bool | `true` | Show the Clawd mascot on idle screens. |
| `mascot_style` | enum | `"sprite"` | `"sprite"` (pixel art, default) or `"ascii"` (legacy block art). |

```toml
[tui]
ascii_icons = false
show_mascot = true
mascot_style = "sprite"
```

Cross-references: [[Feature-Mascot]], [[Feature-TUI-Dashboard]].

### `[tui.theme]`

| Key | Type | Default | Description |
|---|---|---|---|
| `preset` | enum | `"dark"` | One of `"dark"`, `"light"`, `"retro"`. |

```toml
[tui.theme]
preset = "retro"
```

### `[tui.theme.overrides]`

Per-color overrides; every key is optional and accepts a hex (`"#FF8800"`) or named color (`"yellow"`). Overrides are layered on top of the chosen preset. The full list is in [`src/tui/theme.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/tui/theme.rs); commonly overridden keys:

| Key | Type | Description |
|---|---|---|
| `branding_fg` / `branding_bg` | color | Header brand colors. |
| `text_primary` / `text_secondary` / `text_muted` | color | Text tiers. |
| `border_active` / `border_inactive` / `border_focused` | color | Panel borders. |
| `accent_success` / `accent_warning` / `accent_error` / `accent_info` | color | Status accents. |
| `gauge_low` / `gauge_medium` / `gauge_high` / `gauge_background` | color | Cost/progress gauges. |
| `keybind_key` / `keybind_label_bg` / `keybind_label_fg` | color | Keybinding hint chips. |
| `fkey_badge_bg` / `fkey_badge_fg` | color | F-key bar badge colors (per the README spec). |
| `selection_bg` / `selection_fg` | color | List selection. |

```toml
[tui.theme.overrides]
fkey_badge_bg = "#FFAF00"
fkey_badge_fg = "black"
```

### `[tui.layout]`

| Key | Type | Default | Description |
|---|---|---|---|
| `mode` | enum | `"vertical"` | `"vertical"` or `"horizontal"`. |
| `density` | enum | `"default"` | `"default"`, `"comfortable"`, or `"compact"`. |
| `preview_ratio` | integer (0-100) | `50` | Preview pane width (horizontal) / height (vertical). |
| `activity_log_height` | integer (0-100) | `25` | Activity log pane height as percent. |

```toml
[tui.layout]
mode = "horizontal"
density = "compact"
preview_ratio = 65
activity_log_height = 20
```

---

## `[flags]`

Boolean feature flags. Resolved at startup from compiled defaults → `[flags]` → CLI (`--enable-flag` / `--disable-flag`); see [`src/flags/mod.rs`](https://github.com/CarlosDanielDev/maestro/blob/main/src/flags/mod.rs).

The full set of recognised flags (with compiled defaults):

| Flag | Default | Description |
|---|---|---|
| `continuous_mode` | `true` | Run sessions continuously through the queue. |
| `auto_fork` | `true` | Automatically fork sessions on context overflow. |
| `ci_auto_fix` | `false` | Auto-create fix sessions on CI failure. |
| `review_council` | `false` | Multi-model review council. |
| `model_routing` | `false` | Route tasks to different models per `[models.routing]`. |
| `context_overflow` | `false` | Detect and handle context-window pressure. |
| `turboquant` | `false` | TurboQuant context compression. |

Unknown keys are accepted at parse time but ignored at runtime — they show as "unknown flag" in the Settings screen.

```toml
[flags]
ci_auto_fix    = true
review_council = false
turboquant     = true
```

---

## `[turboquant]`

Experimental KV-cache compression. See [[Feature-TurboQuant-Compression]] for the math; this section is just the schema.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `false` | Master switch — also gated by the `turboquant` feature flag. |
| `bit_width` | integer (1-8) | `4` | Quantization bits — lower = more compression, lower fidelity. |
| `strategy` | enum | `"turboquant"` | `"turboquant"`, `"polarquant"`, or `"qjl"`. |
| `apply_to` | enum | `"both"` | `"keys"`, `"values"`, or `"both"`. |
| `auto_on_overflow` | bool | `false` | Activate compression only when nearing context overflow. |
| `fork_handoff_budget` | integer | `4096` | Max tokens in a compressed fork-handoff prompt. `0` = no limit. |
| `system_prompt_budget` | integer | `2048` | Max tokens in the compacted system prompt sent on session promote. |
| `knowledge_budget` | integer | `4096` | Max tokens in the `.maestro/knowledge.md` snippet injected per session. |

```toml
[turboquant]
enabled = true
bit_width = 4
strategy = "turboquant"
apply_to = "both"
auto_on_overflow = false
fork_handoff_budget = 4096
system_prompt_budget = 2048
knowledge_budget = 4096
```

---

## `[adapt]`

Settings for the `maestro adapt` command (PRD → milestone-and-issue plan generator).

| Key | Type | Default | Description |
|---|---|---|---|
| `milestone_naming` | enum | `"ai"` | `"standard"` (infer from existing milestones, e.g. semver), `"ai"` (let Claude name them), or `"custom"`. |
| `milestone_template` | string? | unset | Required when `milestone_naming = "custom"`. Supports `{n}` (index) and `{title}` placeholders. |

```toml
[adapt]
milestone_naming = "ai"
```

Cross-reference: [[Feature-Adapt-Pipeline]].

---

## `plugins` (top-level array of tables)

Hook-style plugins are an array of tables at the **top of the file** (not nested under any section). Each entry runs a shell command on a hook event.

| Key | Type | Default | Description |
|---|---|---|---|
| `name` | string | required | Display name. |
| `on` | string | required | Hook event (e.g. `"session_completed"`, `"pr_created"`). |
| `run` | string | required | Shell command. |
| `timeout_secs` | integer? | unset | Per-plugin timeout override. |

The empty form `plugins = []` is the conventional default. To add plugins, use the `[[plugins]]` array-of-tables form:

```toml
[[plugins]]
name = "notify-slack"
on = "session_completed"
run = "curl -X POST $SLACK_WEBHOOK -d '{\"text\":\"done\"}'"
timeout_secs = 10
```

Cross-reference: [[Feature-Plugin-System]].

---

## Discrepancy ledger (post-v0.28.0)

For maintainers and reviewers — known doc/code mismatches captured while writing this page:

- **Legacy `sessions.hollow_max_retries`** is still accepted but deprecated; prefer `[sessions.hollow_retry]`. The deprecation warning fires once per boot.
- **`[github]` vs `[provider]` precedence**: `[provider]` wins when `kind = "github"`. New configs should pick one and stay there.
- **`[modes]` is empty by default in `maestro.toml`**; built-in modes (`orchestrator`, `vibe`, `review`) live in code, not in TOML.
- **`permission_mode = "bypassPermissions"`** is intentionally *opt-in* — defaulting to `"default"` keeps fresh installs safe. The example in the repo's `maestro.toml` opts in.
- **`[tui.theme] preset = "retro"`** is supported (alongside `"dark"` and `"light"`).
- **TurboQuant `bit_width` valid range is 1-8**; the README quotes 2-8 and is slightly inaccurate.
- **Top-level `plugins = []`** — the empty form is just a TOML convenience; the array-of-tables form `[[plugins]]` is what gets parsed when entries exist.
- **Unknown flag values are silently dropped** (booleans only); a non-boolean is a hard parse error.

---

## Full example

The file below is a working `maestro.toml` shipped with this repository (snapshot as of v0.28.0). Use it as a starting point. For the multi-agent `[agents]` table, see [[Multi-Agent Providers]]. For team preset paths (`~/.config/maestro/maestro/teams/` and `<repo>/.maestro/teams/`), see [[Team Orchestration]].

> **Read before copying.** This example sets `[sessions] permission_mode = "bypassPermissions"`, which is only safe because every maestro session in this repo runs in an isolated git worktree (see [[Feature-Bypass-Review-Mode]]). If you copy this file into a project that does NOT use worktree isolation, change `permission_mode` to `"default"` first. The same applies to `[provider] auto_merge` and `[gates.ci_auto_fix] enabled` — review each before keeping the value.

```toml
plugins = []

[project]
repo = "CarlosDanielDev/maestro"
base_branch = "main"

[sessions]
max_concurrent = 4
stall_timeout_secs = 300
default_model = "opus"
default_mode = "orchestrator"
permission_mode = "bypassPermissions"
allowed_tools = []
max_retries = 2
retry_cooldown_secs = 60
max_prompt_history = 100

[sessions.hollow_retry]
policy = "intent-aware"
work_max_retries = 1
consultation_max_retries = 0

[sessions.context_overflow]
overflow_threshold_pct = 70
auto_fork = true
commit_prompt_pct = 50
max_fork_depth = 5

[sessions.conflict]
enabled = true
policy = "warn"

[sessions.completion_gates]
enabled = true

[[sessions.completion_gates.commands]]
name = "fmt"
run = "cargo fmt --check"
required = true

[[sessions.completion_gates.commands]]
name = "clippy"
run = "cargo clippy -- -D warnings"
required = true

[[sessions.completion_gates.commands]]
name = "test"
run = "cargo test"
required = true

[budget]
per_session_usd = 5.0
total_usd = 50.0
alert_threshold_pct = 80

[github]
issue_filter_labels = ["maestro:ready"]
auto_pr = true
cache_ttl_secs = 300
auto_merge = false
merge_method = "merge"

[notifications]
desktop = true
slack = false
slack_rate_limit_per_min = 10

[provider]
kind = "github"
issue_filter_labels = ["maestro:ready"]
auto_pr = true
auto_merge = false
merge_method = "squash"
cache_ttl_secs = 300

[models.routing]

[gates]
enabled = true
test_command = "cargo test"
ci_poll_interval_secs = 30
ci_max_wait_secs = 1800

[gates.ci_auto_fix]
enabled = true
max_retries = 3

[review]
enabled = true
command = "gh pr review {pr_number} --comment --body 'Automated review by Maestro'"
reviewers = []

[concurrency]
heavy_task_labels = []
heavy_task_limit = 3

[monitoring]
work_tick_interval_secs = 10

[modes]

[tui]
ascii_icons = false
show_mascot = true
mascot_style = "sprite"

[tui.theme]
preset = "retro"

[tui.theme.overrides]

[tui.layout]
mode = "horizontal"
density = "compact"
preview_ratio = 65
activity_log_height = 20

[flags]

[turboquant]
enabled = true
bit_width = 4
strategy = "turboquant"
apply_to = "both"
auto_on_overflow = false
fork_handoff_budget = 4096
system_prompt_budget = 2048
knowledge_budget = 4096

[adapt]
milestone_naming = "ai"
```

---

See also: [[Architecture]] · [[Feature-Sessions-and-Pool]] · [[Feature-Completion-Gates]] · [[Feature-Multi-Provider-GitHub-Azure]] · [[Feature-TurboQuant-Compression]] · [[Feature-Plugin-System]] · [[Feature-Mode-System]] · [[FAQ-and-Troubleshooting]]
