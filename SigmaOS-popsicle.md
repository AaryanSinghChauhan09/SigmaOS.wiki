# SigmaOS-popsicle

> **Status:** Implemented locally on `main` (`2/2` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-popsicle` (`sigmaos-popsicle`) is the SigmaOS multi-drive parallel USB image flasher with SHA-256 verification.

## Implemented Subcommands & Library API (`sigmaos_popsicle_lib`)

- `flash --image <path> [--sha256 <hex>] --target <dev1> [--target <dev2> ...]` — Verifies source image SHA-256 digests, writes and syncs to multiple targets, re-reads written outputs to verify integrity, rejects `..` path traversal, defaults to `--dry-run`, and supports `--apply` and `--json`.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `2/2` AAA integration tests passing
