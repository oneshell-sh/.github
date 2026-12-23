<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oneshell-sh/.github/main/assets/lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/oneshell-sh/.github/main/assets/lockup-light.svg" />
    <img src="https://raw.githubusercontent.com/oneshell-sh/.github/main/assets/lockup-light.svg" height="44" alt="OneShell" />
  </picture>
</p>

<p align="center">
  <strong>Keep your dotfiles. Lose the lag.</strong><br />
  One drop-in binary for Zsh, Bash, POSIX sh, and dash.
</p>

<p align="center">
  <a href="https://oneshell.sh">Website</a> ·
  <a href="https://oneshell.sh/docs">Docs</a> ·
  <a href="https://oneshell.sh/benchmarks">Benchmarks</a> ·
  <a href="https://oneshell.sh/setup.md">Agent Setup</a> ·
  <a href="https://oneshell.sh/SKILL.md">Agent Skill</a>
</p>

## Install

```sh
curl -fsSL https://oneshell.sh/install.sh | bash
```

Homebrew, `cargo-binstall`, and safe setup details live in [`oneshell-sh/osh`](https://github.com/oneshell-sh/osh) and [setup.md](https://oneshell.sh/setup.md).

## Repositories

| Repository | Purpose |
| --- | --- |
| [oneshell-sh/osh](https://github.com/oneshell-sh/osh) | Multicall Rust shell (`zsh`, `bash`, `rbash`, `sh`, `dash`) with ZLE, completion, and Forge JIT |
| [oneshell-sh/homebrew-tap](https://github.com/oneshell-sh/homebrew-tap) | Official Homebrew tap (`brew tap oneshell-sh/tap && brew trust oneshell-sh/tap && brew install osh`) |
| [oneshell-sh/website](https://github.com/oneshell-sh/website) | Source for [oneshell.sh](https://oneshell.sh), benchmarks, docs, and installer script |
| [oneshell-sh/forge](https://github.com/oneshell-sh/forge) | Fork of [0xtlt/forge](https://github.com/0xtlt/forge) providing the Tier-2 JIT backend for osh |
