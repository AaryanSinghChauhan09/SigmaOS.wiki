# SigmaOS-live-build

> **Status:** Implemented locally on `main` (`3/3` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-live-build` (`sigmaos-live-build`) is the SigmaOS Debian-compatible live ISO & squashfs build orchestrator.

## Implemented Subcommands & Library API (`sigmaos_live_build_lib`)

- `plan --dir <path> [--suite <trixie>] [--arch <amd64|arm64|riscv64>] [--epoch <u64>]` — Generates reproducible `auto/config` scripts and `deb822` `config/archives/sigmaos.sources` files enforcing `Signed-By:`, pinned suites (rejecting `stable`/`testing`), `SOURCE_DATE_EPOCH`, `zstd` squashfs compression, and hybrid UEFI+BIOS GRUB config (`--dry-run` default, `--apply`, `--json`).
- `validate --dir <path>` — Audits existing live-build workspace trees for `Signed-By:` compliance and absence of `apt-key` or floating suites.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `3/3` AAA integration tests passing
