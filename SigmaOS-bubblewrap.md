# SigmaOS-bubblewrap

> **Repository:** [SigmaOS-bubblewrap](https://github.com/AaryanSinghChauhan09/SigmaOS-bubblewrap) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Unprivileged user-namespace sandbox planner (`--unshare-all`, `--die-with-parent`, network isolated by default, host `/` rw-bind and `..` traversal forbidden).

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/bwrap_tests.rs`
- **Test Evidence:** `cargo test --offline` — 2/2 AAA integration tests passing (`clippy -D warnings` & `fmt --check` clean)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```
