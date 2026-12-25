# SigmaOS-unattended-upgrades

> **Repository:** [SigmaOS-unattended-upgrades](https://github.com/AaryanSinghChauhan09/SigmaOS-unattended-upgrades) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Automated security-only APT `Origins-Pattern` matcher and blacklist-aware upgrade planner.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/unattended_tests.rs`
- **Test Evidence:** 2/2 AAA integration tests passing, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Connect with `SigmaOS-ISO` `50sigmaos-unattended-upgrades` and `SigmaOS-mintupdate`
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
