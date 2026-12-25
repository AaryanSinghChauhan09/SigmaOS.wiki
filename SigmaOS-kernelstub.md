# SigmaOS-kernelstub

> **Repository:** [SigmaOS-kernelstub](https://github.com/AaryanSinghChauhan09/SigmaOS-kernelstub) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

EFI System Partition (`systemd-boot`) kernel, initrd, and cmdline entry synchronization tool for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **21/21** passing (`20` unit + `1` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
