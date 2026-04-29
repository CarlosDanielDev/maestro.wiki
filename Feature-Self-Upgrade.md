# Self-Upgrade

## What it is

Maestro polls GitHub Releases on startup, compares the latest tag to the running version, and surfaces an upgrade banner when a newer build is available. Pressing `[u]` downloads the new binary, atomically replaces the running executable, prompts for restart, and keeps a backup of the previous binary so a downgrade is one command away.

The subsystem lives in [src/updater/](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater/) and is split into a `checker`, an `installer`, an atomic `replace`, a `lock` to serialize concurrent upgrades, and a `restart` helper. The `UpgradeState` enum in [src/updater/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater/mod.rs) drives the TUI banner.

## When to use it

- A new release ships and you want to switch to it without leaving the TUI.
- You hit a known bug fixed on `main` and need to roll forward fast.
- You want to keep dev/CI install methods (Homebrew, source build) but use in-app upgrade as a quick path between formal upgrades.

## How to use it

When the upgrade banner appears at the bottom of the TUI:

```text
 UPDATE  New version v0.16.2 available  [u]pgrade  [Esc] dismiss
```

Press `u`. The banner cycles through these states (modelled by `UpgradeState`):

| State | What's happening |
|-------|------------------|
| `Hidden` | No upgrade available, banner not shown. |
| `Available(ReleaseInfo)` | New release detected; tag, version, and download URL are loaded. |
| `Downloading { version }` | Binary download in progress (HTTPS GET to a trusted GitHub host). |
| `ReadyToRestart { version, backup_path }` | Binary replaced, prior version saved to `backup_path`. Awaiting `y/n`. |
| `Failed(message)` | Download or replacement failed; banner shows the message. |

Confirm with `y` to relaunch maestro on the new version, `n` to keep the current process running until you exit naturally — the upgrade still takes effect on next launch.

Maestro restricts downloads to a small allow-list of trusted hosts (`github.com`, `objects.githubusercontent.com`) over HTTPS only — see `is_trusted_download_url` in [src/updater/mod.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater/mod.rs). A `MAX_DOWNLOAD_SIZE` of 200 MB caps the downloaded artefact.

### Manual upgrade paths

If you'd rather use your install method directly, the existing channels still work:

```bash
# Homebrew tap
brew upgrade carlosdanieldev/tap/maestro --formula

# From source
git pull && cargo build --release
```

## Configuration

There is no dedicated TOML section for the upgrader at this time; it uses compile-time constants (`GITHUB_REPO`, `TRUSTED_DOWNLOAD_HOSTS`, `MAX_DOWNLOAD_SIZE`). The check happens asynchronously on startup; no setting is required to enable it. Future versions may add an opt-out flag — track that via [Issues](https://github.com/CarlosDanielDev/maestro/issues).

## Caveats / known limits

- The check requires network access on startup. If you launch maestro offline, the banner simply never appears — there is no warning.
- Only released GitHub binaries are auto-installable; pre-release tags and `main` builds are not offered through the in-app upgrade.
- The binary replacement is atomic on POSIX (rename-over-existing-then-execve), but if a concurrent `maestro` process holds an open file handle on Linux you may need to exit it before restart can complete.
- Backup files accumulate next to the binary. If you upgrade often, periodically clean the `*.bak` files.
- If a previous upgrade left a stale lock file, the next attempt fails fast with a "lock held" error — see [src/updater/lock.rs](https://github.com/CarlosDanielDev/maestro/blob/main/src/updater/lock.rs).
- **Integrity model.** The in-app upgrader trusts TLS plus the GitHub Releases host allow-list and enforces a 200 MB size cap. It does **not** independently verify a SHA-256 checksum or signature on the downloaded binary. If you require checksum verification, use the manual install path with `sha256sums.txt` described in [[Installation]] instead of the in-app upgrade.

## Related

- `[[Feature-Doctor-and-Preflight]]`
- `[[Installation]]`
- `[[FAQ-and-Troubleshooting]]`
- `[[CLI-Reference]]`
