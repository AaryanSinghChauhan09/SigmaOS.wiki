# SigmaOS-autopkgtest

> **Repository:** [SigmaOS-autopkgtest](https://github.com/AaryanSinghChauhan09/SigmaOS-autopkgtest) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

DEP-8 (`debian/tests/control`) parser, restriction/arch evaluator, and isolated test planner.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/autopkgtest_tests.rs`
- **Test Evidence:** 2/2 AAA integration tests passing, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Integrate DEP-8 execution into `SigmaOS-ISO` and `SigmaOS-pkgs-deb` CI
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
