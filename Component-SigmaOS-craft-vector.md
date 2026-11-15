# SigmaOS-craft-vector

> Part of the SigmaOS ecosystem — Omarchy parity implementation in Rust.

## Overview
Scalable vector graphics engine.

## Architecture
- **Engine**: Rust `0.1.0`, no_std compatible where possible
- **Tests**: AAA pattern (`_aaa` suffix)
- **CI**: GitHub Actions (fmt, clippy, test)

## Key APIs
`SvgRenderer, VectorPath, AffineMatrix`

## Status
| Check | Status |
|-------|--------|
| `cargo fmt` | Passed |
| `cargo clippy` | Passed |
| `cargo test` | Passed |
| GitHub push | Complete |
