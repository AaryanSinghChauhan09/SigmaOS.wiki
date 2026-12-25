# SigmaOS-mx-tools

> **Status:** Implemented locally on `main` (`2/2` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-mx-tools` (`sigmaos-mx-tools`) is the SigmaOS live-USB, snapshot, and GRUB boot-repair utility suite.

## Implemented Subcommands & Library API (`sigmaos_mx_tools_lib`)

- `boot-repair --device </dev/vda> [--root </mnt/target>] [--mode <uefi|bios|config>] [--out <path>]` — Generates deterministic UEFI (`shim-signed` + `grub-install`), BIOS, and `update-grub` recovery plans with `--dry-run` default, `--apply`, and `--json`.
- `snapshot --source </> --out <snapshot.iso> [--suite <trixie>] [--comp <zstd|xz>]` — Plans pinned-suite live ISO snapshots with `zstd`/`xz` squashfs compression, rejecting floating suites and `..` path traversal.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `2/2` AAA integration tests passing
