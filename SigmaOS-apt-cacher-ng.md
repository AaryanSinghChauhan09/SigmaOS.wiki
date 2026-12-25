# SigmaOS-apt-cacher-ng

> **Repository:** [SigmaOS-apt-cacher-ng](https://github.com/AaryanSinghChauhan09/SigmaOS-apt-cacher-ng) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Pull-through HTTP `.deb` caching proxy with ETag/Last-Modified revalidation, `Remap-*` + `AllowedHosts` enforcement, atomic `.acngmeta` sidecars, and traversal sanitization.

## Architecture & Modules

- **Source Modules:** `src/lib.rs`, `src/cache.rs`, `src/config.rs`, `src/proxy.rs`, `src/main.rs`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **17/17** passing (`13` unit + `4` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
