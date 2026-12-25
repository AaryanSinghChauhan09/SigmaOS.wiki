# SigmaOS-dpkg-dev

> **Status:** Implemented locally on `main` (`6/6` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-dpkg-dev` (`sigmaos-dpkg-dev`) is the SigmaOS Debian-compatible source and binary package build & control-metadata toolchain.

## Implemented Subcommands & Library API (`sigmaos_dpkg_dev_lib`)

- `validate-control <path>` — Parses Deb822 `Source` and `Package` stanzas, enforces valid package naming and supported target architectures (`any`, `all`, `amd64`, `arm64`, `riscv64`).
- `gencontrol` — Expands `${source:Version}`, `${binary:Version}`, `${shlibs:Depends}`, and `${misc:Depends}` into binary `control` files.
- `genchanges` — Computes pure-Rust SHA-256 checksums and file sizes across build artifacts to emit `Format: 1.8` `.changes` upload manifests.
- `buildpackage` — Validates pinned suites (rejecting floating suites like `stable` and `testing`), rejects `..` path traversal, defaults to `--dry-run`, and supports `--apply` and `--json`.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `6/6` AAA integration tests passing
