# Modularisation Sweep Status

Audit of `src/*.rs` files never declared by `lib.rs`/`main.rs`/`mod.rs`
(orphaned modules — dead code that never compiled).

## Completed

| Repo | Result |
|------|--------|
| SigmaOS-system | 259 modules wired; ~10 latent compile errors + 6 logic bugs fixed; 1,986 tests green (single-threaded). Caveat: ~139 modules use unsynchronised `static mut` globals — parallel test runs can race. |
| SigmaOS-posix | 887-line lib.rs split into errno/syscall/path/stat/tests modules; pushed. |
| SigmaOS-pacman | Real modules (pacman/, package, cache, installer, config, error, service) wired; dead pacman.rs removed; 3 latent bugs fixed; 16 tests green; pushed. |
| SigmaOS-apt | cache/installer/package wired; LRU borrow + Vec contains &str fixed; 6 tests green; pushed. |
| SigmaOS-dpkg | status module wired; 7 tests green; pushed. |
| SigmaOS-audit / -auth / -bluetooth | config/error/service wired; pushed. |

## Reverted / pending

- Bulk-wiring `config`/`error`/`service` stubs into 91 repos: 88 failed
  `cargo check` (missing deps e.g. tokio, missing root re-exports,
  `#![no_std]` conflicts). Reverted — requires per-repo repair.
- ~74 repos still have orphaned modules (mostly the config/error/service
  stub pattern). Each needs individual dependency/export fixes.

## Method

1. Scan: `src/*.rs` stems minus `mod` declarations in crate roots.
2. Wire `pub mod` declarations.
3. `cargo check` → fix latent compile errors.
4. `cargo test` → fix logic bugs tests expose.
5. Commit only when green; revert when repair cost is high.
