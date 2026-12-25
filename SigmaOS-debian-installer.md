# SigmaOS-debian-installer

> **Status:** Implemented locally on `main` (`3/3` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-debian-installer` (`sigmaos-debian-installer`) is the SigmaOS preseed & unattended installation planner (`d-i`).

## Implemented Subcommands & Library API (`sigmaos_debian_installer_lib`)

- `audit --preseed <path>` — Security-audits `d-i` preseed files, rejecting cleartext `password` answers and floating suites (`stable`, `testing`).
- `plan --disk </dev/vda> [--suite <trixie>] [--scheme <regular|lvm|crypto>] [--bios] [--out <path>]` — Validates target block devices and pinned suites, synthesizes hardened preseed configs (`CryptoLvm`, `Lvm`, `Regular`), and plans UEFI `shim-signed` + GRUB or BIOS GRUB installation (`--dry-run` default, `--apply`, `--json`).

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `3/3` AAA integration tests passing
