# SigmaOS-repoman

> **Status:** Implemented locally on `main` (`2/2` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-repoman` (`sigmaos-repoman`) is the SigmaOS unified `deb822` APT/PPA and Flatpak repository source manager.

## Implemented Subcommands & Library API (`sigmaos_repoman_lib`)

- `add-deb822 --id <name> --uri <https://...> --suite <trixie> --signed-by <gpg> [--dir <path>]` — Emits `.sources` files enforcing `Signed-By:`, `https://`/`file:///` URIs, pinned suites (rejecting `stable`/`testing`), and `..` path-traversal rejection (`--dry-run` default, `--apply`, `--json`).
- `add-flatpak --name <flathub> --url <https://...> [--dir <path>]` — Manages `.flatpakremote` definitions.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `2/2` AAA integration tests passing
