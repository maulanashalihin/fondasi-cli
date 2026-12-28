# fondasi CLI

One command sets up and scaffolds [fondasi](https://fondasi.dev) Go/Rust/Blood projects — Blood also targets Cloudflare Workers (`blood-cf`).
Pick your OS below — after that, everything is the same `fondasi` command.

## macOS & Linux — install.sh

```sh
curl -fsSL https://fondasi.dev/install.sh | sh
```

Only one stack? Pass a flag (default is all):

```sh
curl -fsSL https://fondasi.dev/install.sh | sh -s -- --go     # Go only
curl -fsSL https://fondasi.dev/install.sh | sh -s -- --rust   # Rust only
curl -fsSL https://fondasi.dev/install.sh | sh -s -- --blood  # Blood only
```

What it does: downloads the prebuilt `fondasi` binary into `~/.local/bin`
(verified against `SHA256SUMS.txt`), then runs `fondasi setup` to install
what's missing — Go toolchain, Rust via rustup, Blood via the official
installer, `just`, `fondasi-new`.
Nothing is reinstalled if already present. Preview first with `--dry-run`.

Prerequisites: `curl` + `git` (`tar` too, for the Go toolchain).

## Windows — install.ps1

Run this in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://fondasi.dev/install.ps1 | iex"
```

What it does: downloads the prebuilt `fondasi.exe` into
`%USERPROFILE%\.fondasi\bin` (verified against `SHA256SUMS.txt`, added to
your user `PATH`), then runs `fondasi setup --all` — native Windows
installs, no WSL needed: Go toolchain, Rust via rustup, `just` via winget.

Prerequisites: none beyond PowerShell (Windows 10/11). Requires x64 —
ARM64 Windows falls back to WSL2 (the script tells you how).

## Creating your application

```sh
fondasi new go my-app      # Go + HTMX + SQLite
fondasi new rust my-app    # Rust + ntex + HTMX + SQLite
fondasi new blood my-app   # Blood + SQLite (one static binary)
fondasi new blood-cf my-app   # Blood + SQLite on Cloudflare Workers (WASM + DO)
```

Then open the new folder in your AI agent and say **"run the dev server"**.
It starts the server with auto-reload, runs the tests, and gives you the
URL — you just describe features in words.

Prefer the terminal?

```sh
cd my-app && make dev            # Go    -> http://localhost:8080
cd my-app && just dev            # Rust  -> http://localhost:8081
cd my-app && ./scripts/dev.sh dev  # Blood -> http://localhost:8082
cd my-app && ./tools/fondasi-cf/cf/build.sh && cd tools/fondasi-cf/cf && wrangler dev  # Blood on CF -> http://localhost:8787
```

## Everyday commands

```sh
fondasi setup [--go|--rust|--blood|--all] [--dry-run]  # install/refresh toolchains + scaffolders
fondasi new <go|rust|blood|blood-cf> [name...]       # scaffold a new app
fondasi doctor                                  # check every tool, report status
fondasi self-update [--check]                  # update this binary
fondasi --version
```

## Troubleshooting

- **`fondasi: command not found`** — open a new terminal so the new `PATH`
  entry loads (`~/.local/bin`, or `%USERPROFILE%\.fondasi\bin` on Windows).
- **Stale scaffolder** — `fondasi setup` always refreshes `fondasi-new`,
  so re-running it is the repair command.
- **Offline / pinned install** — set `FONDASI_VERSION=x.y.z`
  (`$env:FONDASI_VERSION` in PowerShell) to install a specific release.

## Releases

Tagged `cli-v*` (e.g. `cli-v0.1.0`) builds release binaries for
macOS (arm64/x64), Linux (x64), and Windows (x64) via
`.github/workflows/cli-release.yml` and attaches them to the GitHub
Release with `SHA256SUMS.txt`. The installers and `fondasi self-update`
consume those assets — no other setup needed per release.
