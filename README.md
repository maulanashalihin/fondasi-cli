# fondasi CLI

One command to set up and scaffold [fondasi](https://fondasi.dev) Go/Rust projects.

```sh
curl -fsSL https://fondasi.dev/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://fondasi.dev/install.ps1 | iex"
```

## Commands

```sh
fondasi setup [--go|--rust|--all] [--dry-run]  # install toolchains + scaffolders
fondasi new <go|rust> [name...]                # scaffold a new app
fondasi doctor                                  # check every tool, report status
fondasi self-update [--check]                  # update this binary
fondasi --version
```

After scaffolding, the most comfortable workflow: open the app folder in
your AI agent and say **"run the dev server"**.

## Releases

Tagged `cli-v*` (e.g. `cli-v0.1.0`) builds release binaries for
macOS (arm64/x64), Linux (x64), and Windows (x64) via
`.github/workflows/cli-release.yml` and attaches them to the GitHub
Release with `SHA256SUMS.txt`. The installers and `fondasi self-update`
consume those assets — no other setup needed per release.
