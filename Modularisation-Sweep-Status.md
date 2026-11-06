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
| security-authentication / -authorization / -encryption | 6 modules each (audit/auth/crypto/config/error/service); fixed log::info! macros, ComponentError re-export, Atomic/Clone, &str error wrapping; tests green; queued. |
| 31-repo batch (ad, alpine, amd, amqp, cfengine, cypress, envoy, filebeat, github-action, graphql, grpc, http, https, intel, linkerd, mariadb, memcached, metricbeat, mqtt, nomad, presentation, proxy, qubes, rest, security-decryption, sftp, st, tails, vault, whonix, zipkin) | config/error/service wired + deps added (tokio/serde/thiserror/anyhow/toml/serde_json) + root re-exports; all compile, tests green. 6 pushed, 25 queued (remotes not yet created). |

## Reverted / pending

- Bulk-wiring `config`/`error`/`service` stubs into 91 repos: 88 failed
  `cargo check` (missing deps e.g. tokio, missing root re-exports,
  `#![no_std]` conflicts). Reverted — requires per-repo repair.
- **Final repos**: package-manager (created missing Op/Transaction/PackageManagerError),
  terminal (Color/TermError types + stale test removal), keyring/live-iso/settings/panel
  (missing error/panel/store types; fixed 127-char checksum bug), video/ide/nvidia
  (trio wiring + corrupted-file repair), notification (stray mod.rs + no_std attr).
  **Zero orphaned `src/*.rs` modules remain across all SigmaOS repos.**
- **168-repo corrupted-main.rs batch**: all shared `fn main() -> Result<()> { -> Result<()> {`
  corruption + hyphenated struct names (`pub struct audio-recorder`) + missing
  config/error/service trio. Recipe: fix idents, wire mods, qualified service.rs
  imports, regenerate main.rs from detected methods. **146 compiled + committed**
  (8 pushed, 138 queued); 22 reverted for deeper issues.
- Two earlier bulk attempts (69-repo std batch, 91-repo stub batch) were tried and **reverted**: failures were
  repo-specific (inline Config/Result name collisions, missing crate-internal
  modules like `klib`/`productivity`, inter-module deps). Only per-repo
  repair works — recipe below covers the stub pattern; non-stub libs need
  individual review.

## Repeatable recipe (no_std stub pattern)

1. Remove `#![no_std]` (service impls need std).
2. `pub mod config; pub mod error; pub mod service;` in lib.rs.
3. Re-export `Config`, `Error`, `Result` (or `ComponentError`) at root.
4. Add deps the modules import: anyhow, log, serde, thiserror, tokio,
   toml, serde_json (scan `use` + path refs like `toml::`).
5. `impl From<anyhow::Error> for ComponentError` if `?` crosses the boundary
   (variant name varies: `RuntimeError`, `Other`, ... — check the enum).
6. Re-export `ComponentError`/`Result` (not `Error` — that's the derive macro).
7. `log::info!` needs the `!`; `AtomicBool` fields break `Clone` derives;
   `Result<_, &str>` needs `.map_err(|e| anyhow::anyhow!("{}", e))?` in bins.
8. Integration tests need `use <crate_name>::Config;` imports.
9. `cargo check` + `cargo test`; commit only when green.

## Method

1. Scan: `src/*.rs` stems minus `mod` declarations in crate roots.
2. Wire `pub mod` declarations.
3. `cargo check` → fix latent compile errors.
4. `cargo test` → fix logic bugs tests expose.
5. Commit only when green; revert when repair cost is high.
