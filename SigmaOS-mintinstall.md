# SigmaOS-mintinstall

> **Status:** Implemented locally on `main` (`5/5` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-mintinstall` (`sigmaos-mintinstall`) is the SigmaOS curated `.deb` and Flatpak software catalog frontend.

## Implemented Subcommands & Library API (`sigmaos_mintinstall_lib`)

- `search [query] [--category <cat>] [--backend deb|flatpak]` — Searches curated catalog records and ranks publisher-verified applications first.
- `show <id>` — Displays catalog metadata for a `.deb` package or reverse-DNS Flatpak ID.
- `install <id>` / `remove <id>` — Plans `sigmaos-apt` or `flatpak` commands safely with `--dry-run` default, `--apply` audit logging, `--json` output, and `..` path-traversal rejection.
- `plan_local_package` (`captain` parity) — Plans installation of local `.deb` and `.flatpakref` files safely with extension validation and `..` path-traversal guards.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `5/5` AAA integration tests passing
