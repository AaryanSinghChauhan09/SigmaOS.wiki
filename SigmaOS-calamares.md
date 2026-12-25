# SigmaOS-calamares

> **Status:** Implemented locally on `main` (`2/2` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-calamares` (`sigmaos-calamares`) is the SigmaOS graphical system installer framework.

## Implemented Subcommands & Library API (`sigmaos_calamares_lib`)

- `plan --disk </dev/vda> [--suite <trixie>] [--fs <ext4|btrfs>] [--user <name>] [--out-dir <dir>]` — Validates disk device, non-root admin username, pinned suite (rejecting `stable`/`testing`), and `..` path traversal; synthesizes `settings.conf` and ordered module sequences (`partition`, `unpackfs`, `locale`, `users`, `bootloader`) with `--dry-run` default, `--apply`, and `--json`.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `2/2` AAA integration tests passing
