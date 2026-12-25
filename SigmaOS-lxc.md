# SigmaOS-lxc

> **Status:** Implemented locally on `main` (`4/4` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-lxc` (`sigmaos-lxc`) is the SigmaOS unprivileged system container manager & rootfs lifecycle controller.

## Implemented Subcommands & Library API (`sigmaos_lxc_lib`)

- `create <name> [--suite <trixie>] [--memory <512M>]` — Generates unprivileged `lxc` configs with mandatory `u 0 100000 65536` / `g 0 100000 65536` `idmap` entries, `veth` networking, `cgroup2` memory limits, pinned-suite validation (rejecting `stable`/`testing`), and `..` path-traversal rejection.
- `start <name>` / `stop <name>` / `list` — Manages container lifecycle states (`RUNNING` / `STOPPED`) with `--dry-run` default, `--apply`, and `--json`.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `4/4` AAA integration tests passing
