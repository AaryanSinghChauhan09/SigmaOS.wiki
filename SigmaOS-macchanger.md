# SigmaOS-macchanger

> **Repository:** [SigmaOS-macchanger](https://github.com/AaryanSinghChauhan09/SigmaOS-macchanger) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Network interface MAC randomization, locally-administered unicast enforcement, permanent-MAC restoration, and `--dry-run`/`--json` CLI.

## Architecture & Modules

- **Source Modules:** `src/`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **16/16** passing (`12` unit + `4` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
