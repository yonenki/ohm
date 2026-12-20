# Ohm

[![CI](https://github.com/astral-sh/ohm/actions/workflows/ci.yml/badge.svg)](https://github.com/astral-sh/ohm/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)

An experimental fork of the Rust toolchain, designed for fast, highly parallel local development.

Comparing Ohm 1.100.0-17 to upstream Rust, end-to-end development is around 2.29× faster:

<!-- benchmark:sessions -->

| Scope                                      | Rust 1.100.0 | Ohm      | Time saved |
| ------------------------------------------ | ------------ | -------- | ---------- |
| Ruff session                               | 498.27 s     | 195.15 s | 60.83%     |
| uv session                                 | 174.03 s     | 80.00 s  | 54.03%     |
| Codex session                              | 651.62 s     | 282.99 s | 56.57%     |
| ty session                                 | 347.43 s     | 172.97 s | 50.21%     |
| All sessions                               | 1,671.34 s   | 731.11 s | 56.26%     |
| `cargo check`                              | 188.50 s     | 53.22 s  | 71.77%     |
| `cargo test`, `cargo nextest`, `just test` | 987.09 s     | 501.15 s | 49.23%     |
| `cargo clippy`                             | 436.77 s     | 148.61 s | 65.97%     |
| `cargo fmt`                                | 19.39 s      | 5.36 s   | 72.37%     |
| Other commands                             | 36.04 s      | 19.12 s  | 46.96%     |
| All commands                               | 1,667.79 s   | 727.45 s | 56.38%     |

<!-- /benchmark:sessions -->

And disk usage (on APFS) decreases by around 55%:

<!-- benchmark:disk -->

| Scope                 | Rust 1.99.0 | Ohm 1.99.0-11 | Space saved |
| --------------------- | ----------- | ------------- | ----------- |
| Ruff/ty session       | 5.82 GiB    | 3.49 GiB      | 40.06%      |
| Ruff/ty, 2 worktrees  | 10.07 GiB   | 5.91 GiB      | 41.25%      |
| Ruff/ty, 10 worktrees | 52.98 GiB   | 26.46 GiB     | 50.05%      |
| uv session            | 12.09 GiB   | 7.76 GiB      | 35.83%      |
| uv, 2 worktrees       | 16.25 GiB   | 8.55 GiB      | 47.37%      |
| uv, 10 worktrees      | 79.41 GiB   | 32.31 GiB     | 59.31%      |

<!-- /benchmark:disk -->

Compared to upstream, Ohm:

- Enables (by default) existing experimental features (e.g., parallel compiler frontends).
- Implements experimental, performance-oriented features proposed upstream (e.g.,
  [Relink, don't rebuild](https://github.com/rust-lang/compiler-team/issues/790)).
- Fixes various performance bugs and regressions (e.g., around `target/` size increases).
- Implements additional optimizations identified by Codex (e.g., reusing build artifacts between
  `cargo build` and `cargo check`, avoiding rustfmt on unchanged files).

**Warning:** Ohm includes backported and experimental Rust, Cargo, and Clippy optimizations that may
be unsound. This README is human-edited, but all code changes, PR summaries, and additional
documentation were authored entirely by GPT in Codex.

## Installation

This fork also provides a [Windows MSVC development build](docs/windows-msvc.md).

Ohm supports Apple Silicon macOS and x86_64 Linux. Install [rustup](https://rustup.rs/), then
install the latest Ohm release with our standalone installer:

```console
curl --proto '=https' --tlsv1.2 -LsSf \
  https://labs.astral.sh/ohm/install.sh | sh
```

Ohm's installer verifies its embedded archive checksum, installs the complete Rust toolchain, and
registers an exact version and a moving `ohm` alias with rustup, enabling `cargo +ohm` invocations
(e.g., `cargo +ohm check`).

To install an exact version:

```console
curl --proto '=https' --tlsv1.2 -LsSf \
  https://labs.astral.sh/ohm/releases/ohm-1.100.0-17/install.sh | sh
```

Each Ohm release targets a specific upstream Rust release. When a Rust version becomes available,
we replay the optimizations that remain relevant and drop those that have already landed upstream.
Multiple Ohm revisions may target the same Rust release; for example, `ohm-1.97.1-20` and
`ohm-1.97.1-21`.

## Usage

Use rustup's `+toolchain` syntax to select Ohm:

```console
cargo +ohm test
cargo +ohm check
cargo +ohm clippy
cargo +ohm fmt
```

Exact toolchain names have the form `ohm-<rust-version>-<ohm-revision>`.
For example, `cargo +ohm-1.100.0-17 test` selects that installed revision.

Ohm enables dependency-aware rebuild reduction, cached relinking, parallel compiler frontends,
and reuse of previously built registry and workspace dependencies by default.
Opt out with `-Zohm-defaults=no`:

```console
cargo +ohm -Zohm-defaults=no test
```

Run Ohm's garbage collector from any directory to clean up unused build artifacts in idle worktrees
and shared caches.

```console
cargo +ohm gc
```

### `AGENTS.md`

To teach Codex about Ohm, consider adding the following to your `~/.codex/AGENTS.md`:

```markdown
## Ohm Rust toolchain

- Use `cargo +ohm <command>` for all local Cargo commands, including `check`, `test`, `clippy`,
  `fmt`, `metadata`, and external subcommands. Use `rustc +ohm` for direct compiler calls and
  `RUSTUP_TOOLCHAIN=ohm just <recipe>` for task runners.
- Ohm automatically enables `-Zrelink-only`, `-Zpublic-api-hash`, and `-Zthreads=8` when compiling.
  Cargo supplies these flags for you. Direct `rustc +ohm` uses its own defaults.
- Keep a stable, distinct `CARGO_TARGET_DIR` for each worktree. Set `CARGO_BUILD_BUILD_DIR` to a
  separate shared path for all trusted local projects and worktrees using the same Ohm toolchain.
  Keep the shared build directory separate from every worktree target directory, and do not delete
  it when cleaning up an individual project or worktree.
- Create worktrees for local Rust development from an existing Cargo workspace with
  `cargo +ohm worktree add -b <branch> <path> <base>` to seed reusable build state automatically. If
  using custom target directories, pass the new worktree's target directory via `--target-dir`.
- Set `CARGO_UNSTABLE_OHM_PROC_MACRO_TRUST=all` to maximize authenticated registry procedural-macro
  reuse across worktrees. On `cargo +ohm worktree add`, this also opts into importing snapshots
  containing local procedural macros. This opt-in is potentially unsound; avoid it for CI, releases,
  etc.
- Set `CARGO_UNSTABLE_OHM_NATIVE_TOOL_TRUST=all` to maximize reuse of authenticated registry build
  scripts and native-tool helpers across worktrees. This opt-in is potentially unsound; avoid it for
  CI, releases, etc.
- Use `cargo +ohm -Zohm-defaults=no <command>` to disable Ohm's automatic experimental defaults. Use
  plain `cargo <command>` and the repository's normal toolchain for CI and production builds.
```

## Philosophy

Rust's compile times and disk usage are emerging as bottlenecks in day-to-day development,
especially as agents enable us to parallelize across (dozens of) worktrees.

Ohm enables experimental optimizations to improve Rust's iteration speed and throughput. This is a
deliberate tradeoff: we accept the risks of experimental implementations in local development, where
the blast radius of bugs is comparatively limited and the benefits of faster iteration are
substantial (while continuing to use the official toolchain for production builds).

Ohm is authored entirely by the GPT model series in Codex. Agents lower the cost of implementing,
testing, and refining ideas. When an optimization proves useful, we can propose it upstream. To
keep that path open, Ohm avoids _fundamental_ changes to the Rust toolchain, such as introducing a
stateful development server.

For details on the optimizations Ohm enables and their measured impact, see
[Optimizations](docs/optimizations.md).

Ohm's patches are maintained in the following repositories:

- [`ohm-rust`](https://github.com/astral-sh/ohm-rust): Rust compiler and standard library.
- [`ohm-cargo`](https://github.com/astral-sh/ohm-cargo): Cargo.
- [`ohm-rust-clippy`](https://github.com/astral-sh/ohm-rust-clippy): Clippy.
- [`ohm-rustfmt`](https://github.com/astral-sh/ohm-rustfmt): rustfmt.

## Benchmarks

See the [benchmark guide](BENCHMARKS.md) for details.

<!-- benchmark:developer-workflows -->

| Project | Workflow                          | Rust 1.100.0 | Ohm 1.100.0-17 | Time saved |
| ------- | --------------------------------- | ------------ | -------------- | ---------- |
| Ruff/ty | Edit → focused test               | 16.68 s      | 12.22 s        | 26.77%     |
| Ruff/ty | Edit dependency → downstream test | 20.80 s      | 13.95 s        | 32.95%     |
| Ruff/ty | Edit → check → test → check       | 30.01 s      | 20.99 s        | 30.08%     |
| Ruff/ty | Check → build → check             | 112.91 s     | 59.80 s        | 47.04%     |
| Ruff/ty | Edit → fmt → clippy → test        | 34.06 s      | 23.49 s        | 31.02%     |
| uv      | Edit → focused test               | 25.97 s      | 9.90 s         | 61.88%     |
| uv      | Edit dependency → downstream test | 24.41 s      | 4.99 s         | 79.55%     |
| uv      | Edit → check → test → check       | 27.88 s      | 13.03 s        | 53.26%     |
| uv      | Check → build → check             | 147.13 s     | 66.07 s        | 55.10%     |
| uv      | Edit → fmt → clippy → test        | 31.18 s      | 18.07 s        | 42.05%     |
| Codex   | Edit → focused test               | 47.13 s      | 26.98 s        | 42.76%     |
| Codex   | Edit dependency → downstream test | 61.36 s      | 4.65 s         | 92.42%     |
| Codex   | Edit → check → test → check       | 41.05 s      | 25.83 s        | 37.07%     |
| Codex   | Check → build → check             | 233.93 s     | 127.36 s       | 45.56%     |
| Codex   | Edit → fmt → clippy → test        | 44.90 s      | 25.65 s        | 42.86%     |

<!-- /benchmark:developer-workflows -->

**Direct edits** modify the crate being checked, linted, or tested:

<!-- benchmark:direct -->

| Project | Workflow               | Edited crate | Rust 1.100.0 | Ohm 1.100.0-17 | Speedup |
| ------- | ---------------------- | ------------ | ------------ | -------------- | ------- |
| uv      | `cargo check`          | `uv`         | 2.72 s       | 1.78 s         | 1.53×   |
| uv      | `cargo clippy`         | `uv`         | 4.08 s       | 2.53 s         | 1.61×   |
| uv      | `cargo test --test it` | `uv`         | 22.09 s      | 8.58 s         | 2.58×   |
| Codex   | `cargo check`          | `codex-core` | 5.43 s       | 4.01 s         | 1.36×   |
| Codex   | `just clippy`          | `codex-core` | 22.90 s      | 16.70 s        | 1.37×   |
| Codex   | `just test`            | `codex-core` | 33.97 s      | 21.95 s        | 1.55×   |

<!-- /benchmark:direct -->

**Indirect edits** modify a dependency's implementation without changing its public API, so Ohm can
avoid rebuilding unchanged dependents:

<!-- benchmark:dependency -->

| Project | Workflow               | Edited dependency    | Rust 1.100.0 | Ohm 1.100.0-17 | Speedup |
| ------- | ---------------------- | -------------------- | ------------ | -------------- | ------- |
| uv      | `cargo check`          | `uv-normalize`       | 12.23 s      | 0.56 s         | 21.82×  |
| uv      | `cargo clippy`         | `uv-normalize`       | 16.69 s      | 0.71 s         | 23.57×  |
| uv      | `cargo test --test it` | `uv-normalize`       | 24.36 s      | 2.41 s         | 10.12×  |
| Codex   | `cargo check`          | `codex-utils-string` | 20.98 s      | 0.86 s         | 24.37×  |
| Codex   | `just clippy`          | `codex-utils-string` | 44.73 s      | 1.08 s         | 41.36×  |
| Codex   | `just test`            | `codex-utils-string` | 62.83 s      | 3.90 s         | 16.09×  |

<!-- /benchmark:dependency -->

**Other common cases** include build-to-check reuse, formatting, and worktree startup:

<!-- benchmark:features -->

| Project | Workflow                 | Package              | Rust 1.100.0 | Ohm     | Speedup |
| ------- | ------------------------ | -------------------- | ------------ | ------- | ------- |
| uv      | Check after build        | `uv`                 | 75.16 s      | 12.36 s | 6.08×   |
| uv      | Shared-worktree build    | `uv-normalize`       | 9.29 s       | 0.56 s  | 16.70×  |
| Codex   | Check after build        | `codex-core`         | 139.31 s     | 31.42 s | 4.43×   |
| Codex   | No-op formatting         | Workspace            | 12.94 s      | 0.20 s  | 63.71×  |
| Codex   | Formatting after an edit | `codex-core`         | 13.23 s      | 0.34 s  | 39.16×  |
| Codex   | Shared-worktree build    | `codex-utils-string` | 4.17 s       | 0.62 s  | 6.72×   |
| ty      | Worktree startup (ext4)  | `ty_python_semantic` | 113.48 s     | 58.15 s | 1.95×   |
| ty      | Worktree startup (Btrfs) | `ty_python_semantic` | 132.60 s     | 61.08 s | 2.17×   |
| Ruff    | Doctests                 | Selected crates      | 17.980 s     | 1.982 s | 9.07×   |

<!-- /benchmark:features -->

## License

Ohm is licensed under either of

- Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or
  <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in Ohm
by you, as defined in the Apache-2.0 license, shall be dually licensed as above, without any
additional terms or conditions.
