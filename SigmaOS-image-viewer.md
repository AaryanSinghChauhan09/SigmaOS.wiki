# SigmaOS-image-viewer

> **Repository:** [SigmaOS-image-viewer](https://github.com/AaryanSinghChauhan09/SigmaOS-image-viewer) · **License:** `GPL-3.0-or-later` · **Safety:** `#![forbid(unsafe_code)]`

Image metadata engine — decoder-free format detection + header dimensions (PNG/JPEG/GIF/WebP/BMP/SVG/TIFF/AVIF).

## Architecture & Modules

- **Source Modules:** `src/dims.rs, src/format.rs, src/lib.rs, src/main.rs`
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
