# devpurge

A safe, modular macOS CLI script to reclaim disk space from developer caches, build artifacts, and toolchains.

By default, `devpurge` only cleans **re-downloadable caches**—it never touches your project directories or Docker volumes unless you explicitly ask for them.

## Install

### Homebrew (recommended)

```bash
brew install agmmnn/tap/devpurge
```

### Single command (`curl`)

```bash
curl -fsSL https://raw.githubusercontent.com/agmmnn/devpurge/master/devpurge -o /opt/homebrew/bin/devpurge && chmod +x /opt/homebrew/bin/devpurge
```

### From source

```bash
git clone https://github.com/agmmnn/devpurge.git
chmod +x devpurge/devpurge
ln -s "$(pwd)/devpurge/devpurge" /usr/local/bin/devpurge
```

## Usage

```bash
# Preview what would be cleaned (no files deleted)
devpurge --dry-run

# Clean safe developer caches (default)
devpurge

# Clean specific modules only
devpurge --only bun,uv,npm

# Include deep caches (Playwright, Electron/node-gyp, Xcode DerivedData & simulators)
devpurge --deep

# Clean project build/dependency folders untouched for 30+ days
devpurge --projects ~/Projects --days 30 --dry-run
devpurge --projects ~/Projects --days 30

# Clean safe caches + deep caches + Docker (keeps volumes) + system logs
devpurge --all
```

## Modules

| Scope | Modules |
| :--- | :--- |
| **Default (safe caches)** | `npm`, `yarn`, `pnpm`, `bun`, `uv`, `pip`, `poetry`, `composer`, `brew`, `cargo`, `go`, `pod` |
| **`--deep`** | `playwright`, `electron` (`electron`, `electron-builder`, `node-gyp`), `xcode` (`DerivedData`, downloads, unavailable simulators) |
| **`--docker`** | Unused containers, images, and build cache (volumes preserved unless `--docker-volumes` is also passed) |
| **`--system`** | User crash/diagnostic logs (and ASL logs via `sudo` only if present) |
| **`--projects <dir>`** | `node_modules`, `.next`, `.turbo`, `.nuxt`, `.svelte-kit`, `.parcel-cache`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, Rust `target` (verified via sibling `Cargo.toml`) |

## Options

| Flag | Description |
| :--- | :--- |
| `-n`, `--dry-run` | Show estimated reclaimable space without deleting anything |
| `--only <list>` | Run only comma-separated modules (e.g. `bun,uv,brew`) |
| `--projects <dir>` | Clean project artifacts inside `<dir>` (refuses `/` and `$HOME`) |
| `--days <N>` | With `--projects`, only remove folders untouched for `N` days |
| `--deep` | Include Playwright, Electron/node-gyp, and Xcode/simulator caches |
| `--docker` | Prune unused Docker containers, images, and build cache |
| `--docker-volumes` | Also prune unused Docker volumes (requires `--docker` + confirmation) |
| `--system` | Clean crash/diagnostic logs |
| `--all` | Run defaults + `--deep` + `--docker` + `--system` |
| `--list` | List all available modules |
| `-y`, `--yes` | Skip confirmation prompts |
| `-v`, `--verbose` | Show raw output from underlying tools |
| `-V`, `--version` | Show version |
| `-h`, `--help` | Show help |

## Safety

- **No accidental wipes:** `--projects` refuses `/` and `$HOME` (and system roots), and asks for confirmation when `--days` is `0`.
- **Docker volumes protected:** `--docker` never removes volumes unless `--docker-volumes` is explicitly passed and confirmed.
- **Shim-aware:** Verifies each CLI actually runs before invoking it, skipping uninstalled tools cleanly.
- **Zero dependencies:** Pure Bash 3.2+ (works out of the box with macOS's default `/bin/bash`).
