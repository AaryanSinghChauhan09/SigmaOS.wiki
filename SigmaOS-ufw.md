# SigmaOS-ufw

> **Repository:** [SigmaOS-ufw](https://github.com/AaryanSinghChauhan09/SigmaOS-ufw) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Uncomplicated firewall policy frontend compiling to `nftables` (`table inet sigmaos_ufw`) with default inbound deny.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, tests/ufw_tests.rs`
- **Test Evidence:** 2/2 AAA integration tests passing, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Install as default firewall CLI in `SigmaOS-ISO` and desktop profiles
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
