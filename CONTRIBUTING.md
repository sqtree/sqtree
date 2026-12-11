# Contributing to SQTree

## Prerequisites

- Git and Rustup.
- Rust 1.100.0, with Rustfmt, Clippy, and rust-src (see `rust-toolchain.toml`).
- git-cliff 2.14.2 for changelog and version review.
- Rust-analyzer is recommended but optional.

Run commands from the workspace root. If the approved toolchain or components are missing, install the exact approved versions using Rustup:

```bash
rustup toolchain install 1.100.0 --profile minimal --component rustfmt --component clippy --component rust-src
cargo install git-cliff --version '=2.14.2' --locked
```

Install git-cliff only if the approved version is absent. Tool upgrades and dependencies require review under ADRs 0017 and 0020.

## Governance

Read the [accepted ADRs](docs/adr/) and [approved requirements](docs/requirements/). Follow ADR 0013 gates and ADR 0014 topic branch and integration conventions. Do not develop or push directly to protected `main`. Use an approved topic branch, manual commit validation under ADR 0015, and a pull request with reviewed squash commit message. Explicit acceptance and integration authorization are required even when CI passes.

## Baseline verification

```bash
cargo ws-fmt-check
cargo ws-check
cargo ws-clippy
cargo ws-test
cargo ws-doc-test
cargo ws-doc
```

`cargo ws-fmt` changes source files; use it only within authorized scope. Strict Clippy checks deny warnings. Unsafe Rust is denied by default. Record actual outcomes; resolve significant documentation diagnostics.

## Architecture verification

```bash
cargo ws-metadata
cargo ws-metadata-all-features
cargo ws-tree
cargo ws-tree-normal-build
cargo ws-tree-dev
cargo ws-tree-features
cargo ws-tree-duplicates
cargo metadata --format-version 1 --all-features --locked
cargo tree --workspace --target all --all-features --locked
```

Review declared and resolved dependencies, features, and sources against ADR 0004. The structural workspace has eight members and no dependency edges. Track `Cargo.lock`; review every change. The initialization-specific architecture CI assertions must be updated with an approved capability that introduces dependencies or changes the initial metadata contract. Do not disable required checks to introduce a dependency.

CI uses the pinned toolchain and approved commands, with locked resolution for applicable commands. The strict locked Clippy equivalent is `cargo clippy --workspace --all-targets --locked -- -D warnings`. Review required checks on the intended integration candidate before merge. Database and compatibility testing will follow approved capability requirements and matrices.

## Changelog and release review

```bash
git-cliff --unreleased
git-cliff --bumped-version
```

Treat generated output as advisory. Review the relevant history and previous release baseline; retain meaningful changes, especially breaking changes, deprecations, security corrections and reverts. Do not duplicate prerelease entries. Maintenance-only commits do not independently require a release; deprecations require an appropriate minor release under ADR 0016. Do not use an advisory bump as automatic authority for a version change. Releases, tags, publication and changelog regeneration require applicable authorization. No package is currently publishable.
