# SigmaOS-system76-power

> **Repository:** [SigmaOS-system76-power](https://github.com/AaryanSinghChauhan09/SigmaOS-system76-power) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Power profile (`battery`/`balanced`/`performance`) and hybrid/integrated/discrete GPU switching manager for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **22/22** passing (`21` unit + `1` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
