# SigmaOS-inittab

> **Repository:** [SigmaOS-inittab](https://github.com/AaryanSinghChauhan09/SigmaOS-inittab) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

SysV inittab parser and runlevel action dispatcher: 14 action keywords, per-action runlevel rules, boot+runlevel action plans.

## Architecture & Modules

- **Source Modules:** `src/inittab.rs, src/lib.rs, src/main.rs`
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
