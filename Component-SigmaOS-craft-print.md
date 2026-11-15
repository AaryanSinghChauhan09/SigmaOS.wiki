# SigmaOS-craft-print

> Part of the SigmaOS ecosystem — Omarchy parity implementation in Rust.

## Overview
Pre-press CMYK separation and imposition.

## Architecture
- **Engine**: Rust `0.1.0`, no_std compatible where possible
- **Tests**: AAA pattern (`_aaa` suffix)
- **CI**: GitHub Actions (fmt, clippy, test)

## Key APIs
`CmykProfile, ColorSeparation, Plate`

## Status
| Check | Status |
|-------|--------|
| `cargo fmt` | Passed |
| `cargo clippy` | Passed |
| `cargo test` | Passed |
| GitHub push | Complete |
