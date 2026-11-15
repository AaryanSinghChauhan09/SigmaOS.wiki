# SigmaOS-genoffice-slides

> Part of the SigmaOS ecosystem — Omarchy parity implementation in Rust.

## Overview
Presentation deck generator and transition runner.

## Architecture
- **Engine**: Rust `0.1.0`, no_std compatible where possible
- **Tests**: AAA pattern (`_aaa` suffix)
- **CI**: GitHub Actions (fmt, clippy, test)

## Key APIs
`SlideShow, SlideTransition, ObjectLayer`

## Status
| Check | Status |
|-------|--------|
| `cargo fmt` | Passed |
| `cargo clippy` | Passed |
| `cargo test` | Passed |
| GitHub push | Complete |
