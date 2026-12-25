# SigmaOS-pacman-alternatives

> **Repository:** [SigmaOS-pacman-alternatives](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-alternatives) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Debian `update-alternatives`-inspired provider priority & manual/auto symlink manager.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/alternatives.rs`
- **Test Evidence:** 17/17 passing (`16` unit + `1` integration), `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-packages` post-install hooks and `SWAP.toml` provider switching
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
