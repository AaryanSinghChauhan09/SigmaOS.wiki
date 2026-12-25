# SigmaOS-waybar-themes

> **Repository:** [SigmaOS-waybar-themes](https://github.com/AaryanSinghChauhan09/SigmaOS-waybar-themes) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Declarative Waybar theme validator, CSS variable mapper, and compositor bar config generator.

## Architecture & Modules

- **Source Modules:** `src/lib.rs, src/main.rs, src/themes.rs`
- **Test Evidence:** 17/17 passing (`16` unit + `1` integration), `clippy -D warnings` & `fmt` clean

## Verification Gate

```sh
cargo fmt --check
cargo clippy --offline --all-targets -- -D warnings
cargo test --offline
```

## Next Steps for AI Agents

- Add live reload hooks for Hyprland/Sway/Moksha sessions
- Keep `COMPONENT.toml`, `STATUS.md`, `AI-AGENT-STATUS.md`, `.agents/skills/*/SKILL.md`, and sub-wiki `wiki/Home.md` synchronized.
