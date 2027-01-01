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
  <a href="https://oneshell.sh/blog">Blog</a> ·
  <a href="https://oneshell.sh/blood">Blood Edition</a> ·
  <a href="https://oneshell.sh/setup.md">Agent Setup</a> ·
  <a href="https://oneshell.sh/SKILL.md">Agent Skill</a> ·
  <a href="https://oneshell.sh/llms.txt">llms.txt</a>
</p>

OneShell (`osh`) executes your existing `~/.zshrc`, `~/.bashrc`, and upstream plugins with a built-in Tier-2 JIT and zero LLVM runtime dependency. On `v0.1.7` benchmarks it runs up to `85x` faster on Zsh 50k function calls, `101x` faster on Bash 200k arithmetic loops, and `1.52x` faster on live `zsh-syntax-highlighting`, while passing `1,454 / 1,454` executed Zsh 5.9.3 differential cases and `86 / 86` GNU Bash 5.3 tests.

Note: OneShell (`osh` at [oneshell.sh](https://oneshell.sh)) is a separate project from Oils for Unix ([oils.pub](https://oils.pub)), which also ships a shell named `osh`.

## Install

```sh
curl -fsSL https://oneshell.sh/install.sh | bash
```

Homebrew, `cargo-binstall`, and safe login-shell switching live in [`oneshell-sh/osh`](https://github.com/oneshell-sh/osh) and [setup.md](https://oneshell.sh/setup.md).

## Native MCP server

`osh mcp [zsh|bash|sh|dash]` runs a built-in stdio JSON-RPC 2.0 MCP server (`2025-03-26` / `2024-11-05`) with four lazily forked resident shell workers (`bash`, `zsh`, `sh`, `dash`) and 8 tools (`inspect`, `exec`, `snapshot`, `restore`, `state`, `snapshots`, `reset`, `job`). Zero Python wrapper, zero Tokio or LLVM runtime. See the [MCP server docs](https://oneshell.sh/docs#mcp) and [`docs/agent.md`](https://github.com/oneshell-sh/osh/blob/main/docs/agent.md).

## Repositories

| Repository | Purpose |
| --- | --- |
| [oneshell-sh/osh](https://github.com/oneshell-sh/osh) | Stable Rust multicall shell (`zsh`, `bash`, `rbash`, `sh`, `dash`) with ZLE, completion, and Forge JIT (`v0.1.9`) |
| [oneshell-sh/osh-blood](https://github.com/oneshell-sh/osh-blood) | Experimental Blood `v0.0.30` rewrite (`v0.1.0-alpha.11`, `9.06 MiB` LTO binary, pure-Blood x86-64/ARM64 OSR JIT; not for login shells) |
| [oneshell-sh/homebrew-tap](https://github.com/oneshell-sh/homebrew-tap) | Official Homebrew tap (`brew tap oneshell-sh/tap && brew trust oneshell-sh/tap && brew install osh`) |
| [oneshell-sh/website](https://github.com/oneshell-sh/website) | Source for [oneshell.sh](https://oneshell.sh), benchmarks, docs, blog, RSS, and GEO endpoints |
| [oneshell-sh/forge](https://github.com/oneshell-sh/forge) | Fork of [0xtlt/forge](https://github.com/0xtlt/forge) providing the Tier-2 JIT backend crates (`osh-forge-*`) for `osh` |

## Engineering notes

- [OneShell (osh): Drop-in Zsh and Bash with a Tier-2 JIT](https://oneshell.sh/blog/introducing-oneshell)
- [How osh JIT-compiles hot shell loops without LLVM](https://oneshell.sh/blog/inside-osh-tier2-jit-and-formal-verification)
- [We had a fast shell in Rust. Then we rewrote it in Blood.](https://oneshell.sh/blog/rewriting-oneshell-in-blood)
