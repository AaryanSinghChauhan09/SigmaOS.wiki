# SigmaOS-binutils

> **Repository:** [SigmaOS-binutils](https://github.com/AaryanSinghChauhan09/SigmaOS-binutils) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

GNU `ar` archive reader/writer, thin-archive and long-name-table engine for SigmaOS.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/ar.rs, src/ops.rs`
- **Test Evidence:** 7/7 passing unit tests, `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Add `nm`/`objdump`/`strip` ELF inspection parity modules
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
