# SigmaOS-pve-manager

> **Repository:** [SigmaOS-pve-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-pve-manager) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Unified KVM/LXC node, storage, and backup cluster management plane for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/`
- **Test Evidence:** `cargo test --offline` — **8/8** passing unit tests (`clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
