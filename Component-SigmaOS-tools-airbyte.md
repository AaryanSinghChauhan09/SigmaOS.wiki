# SigmaOS-tools-airbyte

> Part of the SigmaOS Data Science suite — Omarchy Linux enterprise analytics parity.

## Overview
Airbyte ELT pipeline connector engine.

## Architecture
- **Language**: Rust 2021 (`0.1.0`)
- **Tests**: AAA pattern (`_aaa` suffix)
- **CI**: GitHub Actions (fmt, clippy `-D warnings`, cargo test)
- **Zero-Stub Guarantee**: Pure domain logic and real algebraic/data transforms.

## Key APIs
`AirbyteConnector, SchemaField, Record, SyncReport`

## Verification
| Gate | Status |
|------|--------|
| `cargo fmt --all -- --check` | Passed |
| `cargo clippy -- -D warnings` | Passed |
| `cargo test` | Passed |
| Branch | `main` |
