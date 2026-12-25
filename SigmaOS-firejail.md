# SigmaOS-firejail

> **Repository:** [SigmaOS-firejail](https://github.com/AaryanSinghChauhan09/SigmaOS-firejail) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Profile-driven sandbox planner translating security profiles into `sigmaos-bwrap` namespace and mount isolation plans.

## Architecture & Modules

- **Source Modules:** `src/` (`lib.rs`, profile parser, `main.rs`), `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **16/16** passing (`11` unit + `5` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
