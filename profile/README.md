<p align="center">
  <img src="https://raw.githubusercontent.com/oneshell-sh/.github/main/assets/icon.svg" width="64" height="64" alt="OneShell icon" />
</p>

<h1 align="center">OneShell</h1>

<p align="center">
  <strong>Keep your dotfiles. Lose the lag.</strong><br />
  One fast, drop-in Rust binary for Zsh 5.9.3, GNU Bash 5.3, POSIX sh, and dash.
</p>

<p align="center">
  <a href="https://oneshell.sh">Website</a> ·
  <a href="https://oneshell.sh/benchmarks">Benchmarks</a> ·
  <a href="https://oneshell.sh/docs">Documentation</a> ·
  <a href="https://oneshell.sh/setup.md">Agent Setup</a>
</p>

## Install

```sh
curl -fsSL https://oneshell.sh/install.sh | bash
```

Or install with Homebrew or `cargo-binstall`:

```sh
brew tap oneshell-sh/tap
brew install osh

# or with cargo-binstall (installs to ~/.cargo/bin/osh; shims go to ~/.cargo/libexec/osh)
cargo binstall osh
osh install-shims
```

Try `osh zsh` first without modifying `/bin` or your existing shells. Run `osh shims-dir` to see the active shims directory (`~/.local/libexec/osh`, `~/.cargo/libexec/osh`, or `$(brew --prefix)/opt/osh/libexec/osh`). To set it as your default login shell, register the dialect shim (`.../libexec/osh/zsh` or `.../libexec/osh/bash`) in `/etc/shells` and run `chsh -s` (never bare `osh`). Revert `chsh` to a system shell (lookup with `PATH=/usr/bin:/bin`) before uninstalling (`--uninstall` or `brew uninstall osh`); see the [Agent Setup Runbook](https://oneshell.sh/setup.md) for guided setup and rollback.

## Repositories

| Repository | Purpose |
| --- | --- |
| [oneshell-sh/osh](https://github.com/oneshell-sh/osh) | Multicall Rust shell (`zsh`, `bash`, `rbash`, `sh`, `dash`) with ZLE, completion, and Forge JIT |
| [oneshell-sh/forge](https://github.com/oneshell-sh/forge) | Lightweight Tier-2 JIT compiler backend (`osh-forge-*`) with zero LLVM runtime dependency |
| [oneshell-sh/website](https://github.com/oneshell-sh/website) | Source for [oneshell.sh](https://oneshell.sh), benchmarks, docs, and installer script |
| [oneshell-sh/homebrew-tap](https://github.com/oneshell-sh/homebrew-tap) | Official Homebrew tap (`brew tap oneshell-sh/tap && brew install osh`) |

## Highlights

- **Speed (warm default JIT, Ryzen 7 8845HS):** up to **129x** faster than Zsh 5.9.3 on function calls, **95x** faster than Bash 5.3 on arithmetic loops, and **2.09x** faster on live `zsh-syntax-highlighting`.
- **Compatibility:** `1,454 / 1,454` Zsh 5.9.3 differential suite, `86 / 86` GNU Bash 5.3 official suite, and 26 built-in standard Zsh modules.
- **License:** dual-licensed under `MIT OR Apache-2.0`.

## Brand assets

Canonical brand icons live in [`assets/`](https://github.com/oneshell-sh/.github/tree/main/assets):

- `assets/icon.svg` (rounded-square SVG mark)
- `assets/icon-square.svg` (full-bleed square SVG for masked avatars)
- `assets/icon-512.png` (512 x 512 full-bleed PNG for GitHub Org and social profiles)
