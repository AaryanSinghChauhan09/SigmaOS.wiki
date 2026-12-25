# SigmaOS-tor

> **Repository:** [SigmaOS-tor](https://github.com/AaryanSinghChauhan09/SigmaOS-tor) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Onion-routing stream-isolation policy planner and `torrc` / `ControlPort` validator for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **15/15** passing (`10` unit + `5` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
