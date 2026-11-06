# SigmaOS-sway

## Current implementation

This Rust crate is a metadata-only scaffold. Its public descriptor reports the
Cargo package name and the `scaffold` status; it does not provide operational
component behavior. Sway configuration generation, compositor IPC, and session integration are
not implemented.

## Development

```sh
cargo fmt --all -- --check
cargo check --all-targets
```

Arch Linux-inspired component for SigmaOS.

## Inspiration

This component is inspired by Arch Linux to provide:
- Lightweight, fast functionality
- KISS principle adherence
- Minimal dependencies
- Clear documentation

## Status

- Architecture: Designed
- Implementation: Scaffold (metadata only)
- Testing: Descriptor contract only
