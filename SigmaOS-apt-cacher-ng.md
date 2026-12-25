# SigmaOS-apt-cacher-ng

> **Repository:** [SigmaOS-apt-cacher-ng](https://github.com/AaryanSinghChauhan09/SigmaOS-apt-cacher-ng) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Local `.deb` caching proxy and fetch-policy validator for SigmaOS (`127.0.0.1:3142` loopback default, offline cache hits, `..` traversal and floating-suite rejection).

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/cacher_tests.rs`
- **Test Evidence:** `cargo test --offline` — 2/2 AAA integration tests passing (`clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
