# SigmaOS-session-logger

> **Repository:** [SigmaOS-session-logger](https://github.com/AaryanSinghChauhan09/SigmaOS-session-logger) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Session and command audit logger — login/logout event journal, last(1)-style session queries, audit trail (systemd-logind-inspired).

## Architecture & Modules

- **Source Modules:** `src/event.rs, src/lib.rs, src/main.rs, src/manager.rs, src/session.rs, src/store.rs`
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
