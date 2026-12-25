# SigmaOS-syscall-dispatcher

> **Repository:** [SigmaOS-syscall-dispatcher](https://github.com/AaryanSinghChauhan09/SigmaOS-syscall-dispatcher) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Table-driven syscall routing: x86_64 nr table, handler dispatch, ENOSYS semantics, per-call audit hook.

## Architecture & Modules

- **Source Modules:** `src/dispatch.rs, src/lib.rs, src/main.rs`
- **Test Evidence:** `cargo test --offline` — 8/8 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
