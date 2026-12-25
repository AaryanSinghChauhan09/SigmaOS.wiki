# SigmaOS-job-control

> **Repository:** [SigmaOS-job-control](https://github.com/AaryanSinghChauhan09/SigmaOS-job-control) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

POSIX job-control table: foreground/background/stopped jobs, terminal fg pgid, SIGTSTP/SIGTTIN/SIGTTOU/SIGCONT routing decisions.

## Architecture & Modules

- **Source Modules:** `src/jobs.rs, src/lib.rs, src/main.rs`
- **Test Evidence:** `cargo test --offline` — 20/20 passing (`19` unit + `1` integration)

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
