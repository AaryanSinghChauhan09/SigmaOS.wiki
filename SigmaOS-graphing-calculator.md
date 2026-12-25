# SigmaOS-graphing-calculator

> **Repository:** [SigmaOS-graphing-calculator](https://github.com/AaryanSinghChauhan09/SigmaOS-graphing-calculator) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Graphing calculator — expression parser/evaluator (~25 fns) + sparkline/SVG plotting (Qalculate-inspired).

## Architecture & Modules

- **Source Modules:** `src/expr.rs, src/lib.rs, src/main.rs, src/plot.rs`
- **Test Evidence:** `cargo test --offline` — 12/12 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
