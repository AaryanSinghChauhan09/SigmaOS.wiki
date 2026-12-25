# SigmaOS-io-uring

> **Repository:** [SigmaOS-io-uring](https://github.com/AaryanSinghChauhan09/SigmaOS-io-uring) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

io_uring SQ/CQ ring protocol model: SQE/CQE queues, power-of-two rings, overflow and completion-matching semantics.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/ring.rs`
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
