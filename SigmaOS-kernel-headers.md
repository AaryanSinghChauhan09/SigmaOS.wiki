# SigmaOS-kernel-headers

> **Repository:** [SigmaOS-kernel-headers](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-headers) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

UAPI header index: parse linux/*.h defines/enums/structs, symbol DB, header generation.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/uapi.rs`
- **Test Evidence:** `cargo test --offline` — passing unit + integration tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
