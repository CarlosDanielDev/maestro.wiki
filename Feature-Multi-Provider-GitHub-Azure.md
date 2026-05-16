# Multi-Provider Support: GitHub and Azure DevOps

## What it is

Maestro shells out to whichever code-hosting CLI matches the project's git remote. A single `RepoProvider` trait — defined in [src/provider/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/mod.rs) (renamed from `GitHubClient` in v0.22.0) — is implemented by both `GhCliClient` (uses the [`gh`](https://cli.github.com) CLI) and `AzDevOpsClient` (uses [`az`](https://learn.microsoft.com/cli/azure/) with the DevOps extension). The provider is auto-detected from the git remote URL and can be overridden in `maestro.toml`.

> **Heads-up.** This page is about VCS providers (GitHub vs Azure DevOps). For **AI agent providers** (Claude vs Codex vs Qwen vs OpenCode vs Ollama vs MiniMax) see [[Multi-Agent Providers]]. The two concerns are independent — any AI provider can drive sessions against any VCS provider.

Azure DevOps is **stable by default** as of v0.24.0 (#471). The legacy `experimental.azure_devops` startup gate has been retired — if your `maestro.toml` still sets it, the key is harmless and can be deleted. Wizard labels now adapt to the active VCS provider (Iteration vs Milestone) per #470, and the adapt-pipeline materializer routes through iteration paths or milestones depending on `ProviderKind` (#469).

The factory and detector live in [src/provider/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/mod.rs); the provider kind enum is in [src/provider/types.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/provider/types.rs).

## When to use it

- The project is hosted on Azure DevOps and you still want maestro's session pool, gates, and PR automation.
- You're switching a project between providers and want the wiki to keep working without rewriting maestro config.
- You want to verify which provider maestro thinks it's talking to before spending API credits.

If your remote points at `github.com` and you have `gh` installed and authenticated, no configuration is required.

## How to use it

### Auto-detection

`detect_provider_from_remote(url)` returns `ProviderKind::AzureDevops` if the URL contains `dev.azure.com` or `visualstudio.com`, otherwise `ProviderKind::Github`. The match is intentionally loose so SSH (`git@github.com:owner/repo.git`), HTTPS (`https://github.com/owner/repo.git`), and Azure DevOps URLs like `https://dev.azure.com/org/project/_git/repo` all resolve correctly.

Run `maestro doctor` to confirm the provider was detected and the right CLI is reachable:

```text
[OK]   gh installed
[OK]   gh auth
[OK]   git remote
[OK]   maestro.toml present
[OK]   claude CLI
[OK]   gh repo accessible
```

For Azure DevOps repos, `doctor` adds `az cli` and `az identity` checks (see [src/doctor.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/doctor.rs)).

### Explicit configuration

Set `[provider] kind` in `maestro.toml` to override auto-detection or fill in fields the detector cannot infer (Azure DevOps requires `organization` and `az_project`):

```toml
[provider]
kind = "azure_devops"
organization = "my-org"
az_project = "my-project"
issue_filter_labels = ["maestro:ready"]
auto_pr = true
auto_merge = false
merge_method = "squash"
cache_ttl_secs = 300
```

`[provider]` takes precedence over the legacy `[github]` block when both are present. If you migrate from a pre-multi-provider config, leave `[github]` untouched for one release while you verify, then remove it.

### CLI authentication

| Provider | Required CLI | Auth command |
|----------|--------------|---------------|
| GitHub | `gh` | `gh auth login` |
| Azure DevOps | `az` + `azure-devops` extension | `az login` then `az extension add --name azure-devops` |

Maestro never reads your OAuth token directly — it inherits whatever the CLI is configured to use.

## Configuration

See the `[provider]` and `[github]` sections of `[[Configuration-Reference]]`. The `[github]` block is preserved for backwards compatibility; new projects should configure `[provider]` only.

## Caveats / known limits

- The Azure DevOps client is currently `#[allow(dead_code)]`-gated for the parts that haven't been wired into the dispatcher yet (the provider factory itself is wired). Tracking work for full Azure parity should be filed as separate issues.
- Auto-detection cannot pick up self-hosted GitHub Enterprise hostnames automatically — set `[provider] kind = "github"` explicitly for those.
- Some commands assume `gh` (issue browser, PR creation). On Azure DevOps the equivalent calls go through `az repos` and `az boards`; if you see a "command not found" error, run `maestro doctor` first.

## Related

- `[[Feature-Doctor-and-Preflight]]`
- `[[Feature-Issue-Browser]]`
- `[[Feature-PR-Review-Automation]]`
- `[[Configuration-Reference]]`
- `[[Architecture]]`
