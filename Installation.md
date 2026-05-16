# Installation

Maestro ships as a single Rust binary. Choose one of three install paths and verify the result with `maestro doctor`.

## Requirements

- **Rust 1.89+** — pinned in [Cargo.toml](https://github.com/CarlosDanielDev/maestro/blob/main/Cargo.toml) (`rust-version = "1.89"`). Earlier toolchains will not compile.
- **At least one supported agent provider** — Maestro is multi-agent as of v0.25.0. Claude is the default, but any of the six providers will work:
  - **Subprocess providers** (need a local CLI on `PATH`): [Claude Code](https://claude.ai/claude-code) (`claude`), Codex (`codex`), Qwen (`qwen`), OpenCode (`opencode`). The Claude subprocess provider continues to use `claude --print --output-format stream-json` internally.
  - **HTTP providers** (need a reachable endpoint + credentials): Ollama (local `ollama serve`), MiniMax (cloud API).
  See [[Multi-Agent Providers]] for the picker. Run `maestro doctor` to validate whatever you have installed.
- **GitHub CLI** (`gh`) — required when using the GitHub provider (default). `gh auth login` once before running Maestro.
- **Azure CLI** (`az`) — only required if you switch to the Azure DevOps provider (`[provider] kind = "azure_devops"`). Run `az login` first.
- **macOS, Linux, or WSL.** Native Windows is not currently supported.

Maestro shells out to `git`, `gh`, `az`, and whichever agent CLIs you have configured. Network access is required for issue/PR operations and for HTTP agent providers.

## Homebrew (macOS and Linux)

```bash
brew tap CarlosDanielDev/tap
brew install carlosdanieldev/tap/maestro --formula
```

The `--formula` flag is **required**: an unrelated cask named `maestro` exists in homebrew-core, and Brew will pick that one without the disambiguator.

Homebrew installs the man page (`man maestro`) and shell completions automatically — no extra steps.

## Pre-built binary

Download the tarball for your platform from the [latest GitHub Release](https://github.com/CarlosDanielDev/maestro/releases/latest), extract it, and place the `maestro` binary on your `PATH`.

| Platform | Archive |
|----------|---------|
| macOS (Apple Silicon) | `maestro-<version>-aarch64-apple-darwin.tar.gz` |
| macOS (Intel) | `maestro-<version>-x86_64-apple-darwin.tar.gz` |
| Linux (x86_64) | `maestro-<version>-x86_64-unknown-linux-gnu.tar.gz` |

Each release includes `sha256sums.txt`. Verify before extracting:

```bash
shasum -a 256 --ignore-missing -c sha256sums.txt
```

The tarball also bundles a `completions/` directory and a `man/maestro.1` file — see the section below.

## From source

```bash
git clone https://github.com/CarlosDanielDev/maestro.git
cd maestro
cargo build --release
# Binary at target/release/maestro
```

For development you'll want `cargo build` (debug profile, faster compile). The release binary is what you ship.

## Shell completions

Tarballs ship pre-generated completions for bash, zsh, and fish; Homebrew installs them automatically. If you installed from source, generate them with:

```bash
maestro completions bash > ~/.local/share/bash-completion/completions/maestro
maestro completions zsh  > ~/.zfunc/_maestro
maestro completions fish > ~/.config/fish/completions/maestro.fish
```

For zsh, ensure `fpath+=~/.zfunc` is in `~/.zshrc` **before** `compinit` is called, then `source ~/.zshrc`.

## Man page

The Homebrew formula installs a man page; from a tarball you can read it directly:

```bash
man ./man/maestro.1
```

## Verifying the install

```bash
maestro --version    # prints the binary version
maestro doctor       # runs preflight checks: gh, git, claude, config, repo access
```

A green `maestro doctor` report means you're ready for [[Getting Started]]. A failed required check (`FAIL`) blocks `maestro run` unless you pass `--skip-doctor`. Optional checks (`WARN`) are advisory only.

## Updating

Maestro checks for new versions on startup. When an update is available, the dashboard shows an `UPDATE` banner and `[u]` triggers an in-place upgrade with backup and restart confirmation. See [[Self-Upgrade|Feature-Self-Upgrade]] for details.

You can also update via your install method:

```bash
brew upgrade carlosdanieldev/tap/maestro --formula   # Homebrew
git pull && cargo build --release                    # From source
```

## Next steps

- [[Getting Started]] — first-run walkthrough.
- [[Configuration Reference]] — the full `maestro.toml` schema.
- [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]] — when something goes sideways.
