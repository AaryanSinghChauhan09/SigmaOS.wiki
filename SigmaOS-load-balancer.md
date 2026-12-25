# SigmaOS-load-balancer

> **Repository:** [SigmaOS-load-balancer](https://github.com/AaryanSinghChauhan09/SigmaOS-load-balancer) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Backend pool with health checks and selection algorithms (round-robin, smooth weighted round-robin, least-connections).

## Architecture & Modules

- **Source Modules:** `src/health.rs, src/lb.rs, src/lib.rs, src/main.rs, src/pool.rs, src/store.rs`
- **Test Evidence:** `cargo test --offline` — 12/12 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
