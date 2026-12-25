# SigmaOS-cloud-init

> **Repository:** [SigmaOS-cloud-init](https://github.com/AaryanSinghChauhan09/SigmaOS-cloud-init) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Cloud and VM instance initialization (`#cloud-config` YAML parser, SSH authorized keys, users/groups, package/write_files stages) for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/`, `tests/`
- **Test Evidence:** `cargo test --offline` — **33/33** passing (`28` unit + `5` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
