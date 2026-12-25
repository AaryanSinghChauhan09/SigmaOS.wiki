# SigmaOS-apt-cache

> Part of [SigmaOS](https://github.com/AaryanSinghChauhan09) — a modular, rolling-release operating system.

## Overview
SigmaOS component `apt-cache` — package index, binary cache generator (`src/gen.rs`, `src/gendep.rs`, `src/mmap.rs`, `src/tagfile.rs`), `PackageRecord` store with search/show queries, and `.deb` overlay packaging.

**Verified Status:** `cargo fmt --check`, `cargo clippy --offline --all-targets -- -D warnings`, and `cargo test --offline` (`86/86` tests: `63` lib + `16` bin + `7` integration) all passing.

## Build & Test
```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

---

Repository: [github.com/AaryanSinghChauhan09/SigmaOS-apt-cache](https://github.com/AaryanSinghChauhan09/SigmaOS-apt-cache)

## See Also

- [Registry entry](Component-SigmaOS-apt-cache.md)
- [Sub-wiki home](SigmaOS-apt-cache/Home)
- [SigmaOS Home](Home)
