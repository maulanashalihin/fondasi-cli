# AGENTS.md — fondasi-cli

Guidelines for working in this repo. The whole CLI is one Rust
file (`src/main.rs`); the README documents usage for end users,
this file records how the code and releases are maintained.

## Code rules

- `fondasi setup` installs toolchains per stack (`--go`, `--rust`,
  `--blood`; `blood-cf` reuses the Blood toolchain). `fondasi new`
  scaffolds by cloning the stack's starter repo (`go` runs the Go
  scaffolder script, `rust` runs `fondasi-new`, `blood`/`blood-cf`
  clone their repos and strip `.git`).
- Stack names accepted by `new`: `go`, `rust`, `blood`, `blood-cf`
  (plus `golang` alias). When adding/renaming a stack, update every
  enumeration site together: clap doc comments, `prompt_stack`,
  the usage bail, the unknown-stack message, setup next-step tips,
  and the README.
- Verify before committing: `cargo check` clean; for `new` changes,
  smoke-scaffold into a temp dir (`fondasi new <stack> <tmpdir>`)
  and confirm the clone landed. There are currently no unit tests —
  the smoke scaffold is the test.

## Releases (read before tagging)

Releases are tagged `cli-vX.Y.Z` and normally triggered by pushing
the tag, which runs `.github/workflows/cli-release.yml`.
**macOS is never built on GitHub runners for this repo:** the
`macos-latest` jobs hang indefinitely queued for a hosted runner
(observed on `cli-v0.2.4`). The workflow therefore builds only
Linux x86_64 and Windows x86_64, and the macOS archives are built
on the maintainer's Mac and uploaded by hand (see below).

Publish procedure:

1. Bump `version` in `Cargo.toml` (patch bump), run `cargo check`
   once so `Cargo.lock` follows, commit both.
2. Tag and push: `git tag cli-vX.Y.Z && git push origin main cli-vX.Y.Z`.
   Watch the workflow: Linux + Windows jobs must succeed and the
   `release` job creates the GitHub Release with
   `fondasi-x86_64-unknown-linux-gnu.tar.gz`,
   `fondasi-x86_64-pc-windows-msvc.zip`, and a `SHA256SUMS.txt`
   covering just those two.
3. Build macOS locally on this Mac (Apple Silicon):

   ```sh
   cargo build --release --locked --target aarch64-apple-darwin
   cargo build --release --locked --target x86_64-apple-darwin   # rustup target add x86_64-apple-darwin (once)
   cd target/aarch64-apple-darwin/release && tar -czf fondasi-aarch64-apple-darwin.tar.gz fondasi && cd -
   cd target/x86_64-apple-darwin/release && tar -czf fondasi-x86_64-apple-darwin.tar.gz fondasi && cd -
   ```

   (This machine's cargo is the huacnlee fork with shared targets;
   locate outputs with `ls target/<triple>/release/` if the paths
   above differ.)
4. Upload the mac archives and rebuild the checksum file so it
   covers **all five** release assets:

   ```sh
   gh release upload cli-vX.Y.Z target/aarch64-apple-darwin/release/fondasi-aarch64-apple-darwin.tar.gz target/x86_64-apple-darwin/release/fondasi-x86_64-apple-darwin.tar.gz
   # download the linux/windows assets, then:
   shasum -a 256 fondasi-*.tar.gz fondasi-*.zip > SHA256SUMS.txt
   gh release upload cli-vX.Y.Z SHA256SUMS.txt --clobber
   ```

5. Verify: `gh release view cli-vX.Y.Z` lists all four archives +
   `SHA256SUMS.txt`, and `shasum -a 256 -c SHA256SUMS.txt` passes
   against fresh downloads. Only then is the release published
   for `install.sh` / `install.ps1` / `self-update`.

If a macOS GitHub job ever runs again, prefer deleting that
experiment over waiting on a queued runner — local builds are the
supported path. Do not re-add `macos-latest` entries to the
workflow without maintainer sign-off.
