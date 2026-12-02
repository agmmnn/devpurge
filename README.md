# 🧹 devpurge

**Reclaim gigabytes of macOS dev junk in seconds — without breaking your projects.**

Modern dev setups quietly hoard gigabytes across Bun, npm, uv, pnpm, Homebrew, Playwright, Xcode, and Docker. `devpurge` sweeps the safe, re-downloadable caches in one command, previews exactly how much space you'll get back, and keeps your active projects and local databases untouched unless you explicitly ask.

```text
🧹 devpurge (DRY RUN — nothing will be deleted)

Caches & Toolchains
  • npm            would free ~1.53 GB (~/.npm)
  • pnpm           would prune store + clear cache (~210.1 MB)
  • bun            would free ~2.53 GB (~/.bun/install/cache)
  • uv             would free ~1.37 GB (~/.cache/uv)
  • brew           would free ~210.7 MB (~/Library/Caches/Homebrew)
  • playwright     would free ~1.32 GB
  • electron       would free ~413.9 MB

──────────────────────────────────────────
Estimated reclaimable space: 7.56 GB
```

## ⚡ Install

```bash
brew install agmmnn/tap/devpurge
```

<details>
<summary>Alternative: Single command (<code>curl</code>)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/agmmnn/devpurge/master/devpurge -o /opt/homebrew/bin/devpurge && chmod +x /opt/homebrew/bin/devpurge
```

*(On Intel Macs or without Homebrew, install to `~/.local/bin/devpurge` or `/usr/local/bin/devpurge`.)*

</details>

<details>
<summary>Alternative: Install from source</summary>

```bash
git clone https://github.com/agmmnn/devpurge.git
chmod +x devpurge/devpurge
ln -s "$(pwd)/devpurge/devpurge" /usr/local/bin/devpurge
```

</details>

## 🚀 Quick Start

```bash
# 👀 See how much space you can reclaim first (deletes nothing)
devpurge --dry-run

# 🧹 Clean safe, re-downloadable dev caches
devpurge

# 🎯 Target only specific tools
devpurge --only bun,uv,npm

# 🤿 Go deeper (Playwright browsers, Electron/node-gyp, Xcode DerivedData & old simulators)
devpurge --deep

# 📁 Sweep stale build & dependency folders untouched for 30+ days
devpurge --projects ~/Projects --days 30 --dry-run
devpurge --projects ~/Projects --days 30

# 💥 Full sweep (safe caches + deep + Docker without volumes + crash logs)
devpurge --all
```

## 📦 What It Cleans

| Mode | Included Targets |
| :--- | :--- |
| **Default (safe caches)** | `npm`, `yarn`, `pnpm`, `bun`, `uv`, `pip`, `poetry`, `composer`, `brew`, `cargo`, `go`, `pod` |
| **`--deep`** | `playwright` (Chromium/WebKit/Puppeteer caches), `electron` (`electron`, `electron-builder`, `node-gyp`), `xcode` (`DerivedData`, downloads, unavailable iOS simulators) |
| **`--docker`** | Stopped containers, unused images, and build cache *(volumes stay safe unless `--docker-volumes` is passed)* |
| **`--system`** | User crash & diagnostic reports *(and ASL logs via `sudo` only if present)* |
| **`--projects <dir>`** | `node_modules`, `.next`, `.turbo`, `.nuxt`, `.svelte-kit`, `.parcel-cache`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, and Rust `target` *(verified via sibling `Cargo.toml`)* |

## 🛠️ Options

| Flag | What it does |
| :--- | :--- |
| `-n`, `--dry-run` | Preview reclaimable space without deleting anything |
| `--only <list>` | Run only selected comma-separated modules (e.g. `bun,uv,brew`) |
| `--projects <dir>` | Clean project artifacts inside `<dir>` *(refuses `/` and `$HOME`)* |
| `--days <N>` | With `--projects`, only remove folders untouched for `N` days |
| `--deep` | Include Playwright, Electron/node-gyp, and Xcode/simulator caches |
| `--docker` | Prune unused Docker containers, images, and build cache |
| `--docker-volumes` | Also prune unused Docker volumes *(requires `--docker` + confirmation)* |
| `--system` | Clean crash and diagnostic logs |
| `--all` | Run defaults + `--deep` + `--docker` + `--system` |
| `--list` | List all available modules |
| `-y`, `--yes` | Skip confirmation prompts |
| `-v`, `--verbose` | Show raw output from underlying tools |
| `-V`, `--version` | Show version |
| `-h`, `--help` | Show help |

## 🛡️ Built to Be Safe

* **👀 Preview before you purge:** `--dry-run` calculates exact sizes before touching disk.
* **🚧 Guardrails on `--projects`:** Refuses `/` and `$HOME` (plus system roots) and prompts before deleting recent artifacts.
* **🗄️ Local DBs stay intact:** `--docker` never wipes volumes unless you explicitly pass `--docker-volumes` and confirm.
* **🧠 Shim-aware:** Detects whether each CLI actually works (handles Volta/asdf shims cleanly) and skips uninstalled tools without noise.
* **🪶 Zero dependencies:** Pure Bash 3.2+ — works out of the box with macOS's built-in `/bin/bash`.
