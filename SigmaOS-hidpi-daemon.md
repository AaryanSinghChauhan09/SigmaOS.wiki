# SigmaOS-hidpi-daemon

> **Status:** Implemented locally on `main` (`2/2` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-hidpi-daemon` (`sigmaos-hidpi-daemon`) is the SigmaOS Wayland/X11 per-display fractional scaling & mixed-DPI policy daemon.

## Implemented Subcommands & Library API (`sigmaos_hidpi_daemon_lib`)

- `plan --display <name:wxh:mmx_mm> [--out <path>]` — Computes per-monitor DPI and scaling factors (`1.0`, `1.25`, `1.5`, `2.0`) and generates Wayland `monitor=` rules with `--dry-run` default, `--apply`, `--json`, and `..` path-traversal rejection.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `2/2` AAA integration tests passing
