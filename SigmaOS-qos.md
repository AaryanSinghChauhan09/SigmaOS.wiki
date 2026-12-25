# SigmaOS-qos

> **Repository:** [SigmaOS-qos](https://github.com/AaryanSinghChauhan09/SigmaOS-qos) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Token-bucket policer and strict-priority/DRR schedulers for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/bucket.rs, src/lib.rs, src/main.rs, src/queue.rs, src/scheduler.rs`
- **Test Evidence:** `cargo test --offline` — 16/16 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
