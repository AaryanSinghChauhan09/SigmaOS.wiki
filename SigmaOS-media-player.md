# SigmaOS-media-player

> **Repository:** [SigmaOS-media-player](https://github.com/AaryanSinghChauhan09/SigmaOS-media-player) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Playlist/queue engine — M3U/PLS parsing, repeat modes, deterministic seeded shuffle, persistent state.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/playlist.rs, src/queue.rs, src/track.rs`
- **Test Evidence:** `cargo test --offline` — 18/18 passing unit tests

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Wire into `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` and add physical-hardware / end-to-end integration evidence where applicable.
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
