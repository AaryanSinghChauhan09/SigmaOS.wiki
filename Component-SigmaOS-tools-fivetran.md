# SigmaOS-tools-fivetran

> Part of the SigmaOS Data Science suite — Omarchy Linux enterprise analytics parity.

## Overview
Fivetran connector schema validation and sync engine.

## Architecture
- **Language**: Rust 2021 (`0.1.0`)
- **Tests**: AAA pattern (`_aaa` suffix)
- **CI**: GitHub Actions (fmt, clippy `-D warnings`, cargo test)
- **Zero-Stub Guarantee**: Pure domain logic and real algebraic/data transforms.

## Key APIs
`FivetranConnector, FivetranRecord, SyncBatchResult`

## Verification
| Gate | Status |
|------|--------|
| `cargo fmt --all -- --check` | Passed |
| `cargo clippy -- -D warnings` | Passed |
| `cargo test` | Passed |
| Branch | `main` |
