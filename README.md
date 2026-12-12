# Blyx Starter Template

A ready-to-use GitHub template repository for building, testing, and compiling [Blyx](https://www.blyx-lang.space/) (`.blyx`) projects with cross-platform GitHub Actions CI.

Click **Use this template** on GitHub to create your own Blyx project in seconds.

## Quickstart

Install Blyx 0.6.0:

- **macOS / Linux (Homebrew):** `brew install rahulchaube1/blyx/blyx`
- **Windows (Scoop):** `scoop bucket add blyx https://github.com/Rahulchaube1/scoop-blyx && scoop install blyx/blyx`
- **From source (Cargo):** `cargo install --locked --version 0.6.0 blyxc`
- **Prebuilt archives:** https://www.blyx-lang.space/download

Then run locally:

```sh
blyx check
blyx run
blyx test
blyx fmt --check
```

Compile to a native x86-64 executable with the self-hosted Blyx compiler (Linux / Windows x64):

```sh
blyxc build main.blyx --backend selfhost -o starter
./starter
```

## What's included

- `Blyx.toml` — project manifest
- `main.blyx` — runnable numerical vector example (`weighted_mean` and `linear_slope`)
- `tests/smoke.blyx` & `tests/smoke.expected.txt` — automated stdout regression test
- `.github/workflows/ci.yml` — Linux, macOS, and Windows CI powered by `Rahulchaube1/blyxxxx/actions/setup-blyx@blyx-main`

## Links

- Website & Browser Playground: https://www.blyx-lang.space/play
- Language Guide: https://doc.blyx-lang.space/
- Compiler Repository: https://github.com/Rahulchaube1/blyxxxx
- Nest Package Registry: https://nest.blyx-lang.space/
- PLDB Entry: https://pldb.io/concepts/blyx.html
