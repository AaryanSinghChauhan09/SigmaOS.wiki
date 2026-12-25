# SigmaOS-team

> **Repository:** [SigmaOS-team](https://github.com/AaryanSinghChauhan09/SigmaOS-team) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Linux team driver model: aggregated ports, TX runners (roundrobin/activebackup/broadcast/lacp/loadbalance), link-watch failover.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/store.rs, src/team.rs`
- **Test Evidence:** `cargo test --offline` — 10/10 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
