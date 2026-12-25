# SigmaOS-apparmor

> **Repository:** [SigmaOS-apparmor](https://github.com/AaryanSinghChauhan09/SigmaOS-apparmor) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Mandatory Access Control (MAC) profile parser, path-traversal validator, and `enforce`/`complain`/`disable` manager.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/apparmor_tests.rs`
- **Test Evidence:** 2/2 AAA integration tests passing, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Ship default confinement profiles for network and desktop services
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
