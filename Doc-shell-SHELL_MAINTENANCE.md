# Shell Maintenance

## Release Process
1. Run full conformance test suite.
2. `cargo fmt --all && cargo clippy -- -D warnings`.
3. Update CHANGELOG in wiki (not main branch).
4. Push to `main`, tag with `vYYYY.MM`.

## Dependency Updates
- `libc` crate: pin to minor version, update monthly.
- No other shell runtime dependencies.

## Security Patches
Critical: patch within 24h, push directly to `main`.
High: patch within 72h.
Medium/Low: batch in next rolling release.
