# SigmaOS-bubblewrap

> **Repository:** [SigmaOS-bubblewrap](https://github.com/AaryanSinghChauhan09/SigmaOS-bubblewrap) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Unprivileged user-namespace sandbox engine & `unshare` invocation planner (`--unshare-all`, `--share-net`, bind mounts, environment/process options, and `--json` output).

## Architecture & Modules

- **Source Modules:** `src/lib.rs`, `src/sandbox.rs`, `src/main.rs`, `tests/integration_test.rs`
- **Test Evidence:** `cargo test --offline` — **28/28** passing (`27` unit + `1` integration; `clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
