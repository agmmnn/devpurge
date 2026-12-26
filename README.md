# 🧹 devpurge

**Reclaim gigabytes of macOS dev & AI junk in seconds — without breaking your projects.**

Modern dev setups quietly hoard gigabytes across Bun, npm, uv, pnpm, Homebrew, Cursor, Claude, Playwright, Xcode, Docker, and forgotten git worktrees. `devpurge` is a **single-file, zero-dependency** macOS CLI that previews exactly what's eating your disk, sweeps safe re-downloadable caches in one command, and keeps your active code, sessions, and local databases untouched.

**`devpurge --dry-run --all`**

![devpurge --dry-run --all](https://i.imgur.com/YCj1CUc.png)

**`devpurge --projects`**

![devpurge --projects](https://i.imgur.com/jJTrpwd.png)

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

Run **`devpurge`** to open the guided menu. If you're unsure where to start, press **Enter** for a read-only disk report.

```text
  What would you like to do?
  › 1  Explore disk usage   Largest caches and files · read only
    2  Clean caches         Choose tools by size after scanning
    3  Clean projects       Dependencies and build folders
    4  Git worktrees        Only clean, merged checkouts
    5  Claude temp files    Idle sessions older than 24 hours
    6  Processes & ports    Inspect CPU, memory or dev servers
```

Use **↑/↓** and **Enter** or a number. Press **b** to go back or **q** to quit. The menu shows the equivalent command for each task. When picking items, use **Tab** in `fzf` or enter numbers separated by commas. Guided cleanup asks for confirmation before deleting anything.

**For scripts**, running without arguments now prints help when input or output is redirected. Use `devpurge --yes` for the previous automatic default cleanup.

```bash
# 👀 Preview reclaimable space + large items to review (deletes nothing)
devpurge --dry-run

# 🧹 Clean default caches immediately without the menu
devpurge --yes

# 🎯 Interactively pick which caches or project folders to delete (uses fzf if installed)
devpurge --all -i
devpurge --projects ~/Projects -i

# 🤖 Include AI-era caches (Claude debug/MCP/VM, Cursor cache)
devpurge --ai --dry-run

# ♻️ Recoverable mode: move deleted files/dirs to ~/.Trash instead of rm -rf
devpurge --trash --deep

# 🔎 Where did my disk go? (read-only top caches & review)
devpurge --discover

# 🌿 Clean up stale, merged, clean git worktrees left behind by agentic coding
devpurge --worktrees ~/Projects --dry-run

# List temp files left by Claude Code sessions (can reach many GB)
devpurge --claude-tmp --dry-run

# 📁 Sweep stale project build & dependency folders untouched for 30+ days
devpurge --projects ~/Projects --days 30 --dry-run

# 🐍 Also remove Python virtualenvs that a lockfile can rebuild
devpurge --projects ~/Projects --venvs --dry-run

# 📊 Machine-readable JSON output (great for scripts, Raycast, or agents)
devpurge --dry-run --json

# 🔌 See which dev servers are currently occupying TCP ports
devpurge ports

# ⚡ Kill stray dev server(s) on specific port(s) (SIGTERM → SIGKILL, never kills browsers)
devpurge kill 3000 5173

# 🔥 Instant CPU, RAM & swap snapshot to spot runaway processes (add --dev, -w live, or -i to kill)
devpurge top
devpurge top --dev -i
devpurge top --watch

# 💥 Full sweep (safe caches + AI + IDE + deep + Docker without volumes + crash logs)
devpurge --all
```

## 📦 What It Cleans

| Mode | Included Targets |
| :--- | :--- |
| **Default (safe caches)** | `npm`, `node` (compile cache), `yarn`, `pnpm`, `bun`, `uv`, `pip`, `poetry`, `composer`, `brew`, `cargo`, `go`, `pod`, `deno`, `swiftpm`, `gradle` |
| **`--ai`** | `ai` — Claude debug logs & MCP cache, Claude Desktop VM bundles, Cursor `Cache` / `CachedData` *(never touches logins, sessions, or transcripts)* |
| **`--deep`** | Everything in `--ai` + `ide` (VS Code `CachedData`/`VSIXs`/`ShipIt`, JetBrains, `typescript`, `next-swc`), `playwright`, `headless` (stale headless Chrome profiles older than 24 hours and not in use), `electron` (`electron`, `electron-builder`, `node-gyp`), `xcode` (`DerivedData`, downloads, archive export leftovers older than 24 hours, unavailable simulators) |
| **`--docker`** | Stopped containers, unused images, and build cache *(volumes stay safe unless `--docker-volumes` is passed)* |
| **`--system`** | User crash & diagnostic reports *(and ASL logs via `sudo` only if present)* |
| **`--projects <dir>`** | `node_modules`, `.next`, `.turbo`, `.nuxt`, `.svelte-kit`, `.parcel-cache`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, Rust `target` *(verified via sibling `Cargo.toml`)*, and Swift `.build` *(verified via sibling `Package.swift`)*; respects `.devpurge-keep` |
| **`--projects <dir> --venvs`** | Also `.venv` / `venv`, only with a `uv.lock` or `poetry.lock` alongside and when not in use *(others are kept and listed)* |
| **`--worktrees <dir>`** | Secondary git worktrees that are **both clean and merged** *(dirty or unmerged worktrees are always kept)* |
| **`--claude-tmp`** | Temp folders of Claude Code sessions that are **not open and untouched for 24 hours**. Folders that an open session mentions are kept. *(May hold files you never saved elsewhere: check the list first)* |
| **Review (report-only)** | Automatically surfaces large items `devpurge` **never deletes**: Ollama/Hugging Face/LM Studio/Whisper models, Codex runtimes, Docker/OrbStack/Colima VMs, Android AVDs, Xcode Archives, iOS Simulator runtimes, Apple developer docs, Chrome's on-device AI model, Claude/Codex/Antigravity history, Cursor and T3 Code databases, TaskRecorder recordings, Wrangler local state (with `--projects`), `~/Downloads`. Each comes with a short hint on how to free it |

## 🛠️ Subcommands & Options

| Command / Flag | What it does |
| :--- | :--- |
| `devpurge` | Open the guided menu in a terminal |
| `devpurge top` | Instant CPU, memory, swap vitals + Top CPU & RAM hogs (`--dev`, `-l <N>`, `--sort cpu\|mem`, `-w`/`--watch`, `-i`, `--json`) |
| `devpurge ports` | List all active TCP `LISTEN` ports (`PORT`, `PID`, `PROCESS`; supports `--json`) |
| `devpurge kill <port...>` | Stop process(es) listening on port(s) (`SIGTERM` → `SIGKILL`; supports `-f`/`--force`, `--dry-run`, `--json`) |
| `-n`, `--dry-run` | Preview reclaimable space + review section without deleting anything |
| `-i`, `--interactive` | Interactively select which caches or project dirs to clean (`fzf` multi-select or numbered prompt) |
| `--trash` | Move deleted files/dirs to `~/.Trash` instead of `rm -rf` |
| `--only <list>` | Run only selected comma-separated modules (e.g. `bun,uv,ai`) |
| `--ai` | Include AI-era caches (`Claude`, `Cursor`) |
| `--deep` | Include `--ai`, IDE, Playwright, headless Chrome profiles, Electron/node-gyp, and Xcode/simulator caches |
| `--docker` | Prune unused Docker containers, images, and build cache |
| `--docker-volumes` | Also prune unused Docker volumes *(requires `--docker` + confirmation)* |
| `--system` | Clean crash and diagnostic logs |
| `--all` | Run defaults + `--deep` + `--docker` + `--system` |
| `--projects <dir>` | Clean project artifacts inside `<dir>` *(refuses `/` and `$HOME`)* |
| `--venvs` | With `--projects`, also remove lockfile-backed Python virtualenvs that are not in use |
| `--days <N>` | With `--projects`, only remove folders untouched for `N` days |
| `--worktrees <dir>` | Remove clean, merged secondary git worktrees under `<dir>` |
| `--claude-tmp` | List and remove temp files of idle Claude Code sessions, by project. Asks first; never part of `--all` |
| `--exclude <path>` | Exclude a path and its subtree *(repeatable)* |
| `--discover` | Read-only scan of largest items in `~/Library/Caches`, `~/.cache`, `/private/tmp` and your temp folder |
| `--review` | Always show the report-only Review section |
| `--json` | Emit machine-readable JSON output |
| `--no-color` | Disable ANSI colors |
| `--list` | List all available modules |
| `-y`, `--yes` | Skip confirmation prompts |
| `-v`, `--verbose` | Show raw output from underlying tools |
| `-V`, `--version` | Show version |
| `-h`, `--help` | Show help |

## 🛡️ Built to Be Safe

* **👀 Preview before you purge:** `--dry-run` calculates exact sizes before touching disk and surfaces non-deleted heavyweights in a **Review** section.
* **♻️ Recoverable when you want it:** Pass `--trash` to move deleted files/folders to `~/.Trash` instead of permanent removal.
* **🚧 Guardrails everywhere:** `--projects` and `--worktrees` refuse `/` and `$HOME`, respect `--exclude` and `.devpurge-keep` markers, and never touch dirty or unmerged worktrees.
* **🔒 Sessions & local DBs stay intact:** Never deletes Claude/Codex/Gemini session histories, MCP browser profiles, or Docker volumes (unless `--docker-volumes` is explicitly confirmed).
* **🧠 Shim-aware & zero dependencies:** Detects broken Volta/asdf shims cleanly and runs on macOS's built-in `/bin/bash` (Bash 3.2+) with no Python, Node, or runtime required.
