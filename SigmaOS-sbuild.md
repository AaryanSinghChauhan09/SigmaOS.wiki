# SigmaOS-sbuild

> **Repository:** [SigmaOS-sbuild](https://github.com/AaryanSinghChauhan09/SigmaOS-sbuild) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Clean-room Debian package chroot builder (`unshare`/`schroot`), suite pinning, and `SOURCE_DATE_EPOCH` planner.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/sbuild_tests.rs`
- **Test Evidence:** 3/3 AAA integration tests passing, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire clean-room `.deb` builds into `SigmaOS-pkgs-deb` CI
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
