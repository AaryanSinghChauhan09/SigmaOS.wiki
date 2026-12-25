# SigmaOS-cli-router

> **Repository:** [SigmaOS-cli-router](https://github.com/AaryanSinghChauhan09/SigmaOS-cli-router) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Command-routing model: command registry, argv resolution with prefix matching, flag/positional parsing, conflict detection, help generation.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/router.rs`
- **Test Evidence:** `cargo test --offline` — 19/19 passing (`18` unit + `1` integration)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
