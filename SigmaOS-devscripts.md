# SigmaOS-devscripts

> **Status:** Implemented locally on `main` (`6/6` AAA integration tests passing; `cargo fmt`, `cargo clippy -- -D warnings` clean; GitHub repo creation pending `createRepository` rate-limit cooldown) | **Language:** Rust (`#![forbid(unsafe_code)]`) | **License:** `GPL-3.0-or-later`

`SigmaOS-devscripts` (`sigmaos-devscripts`) is the SigmaOS package maintainer & QA automation toolkit.

## Implemented Subcommands & Library API (`sigmaos_devscripts_lib`)

- `dch` — Prepends changelog entries with pinned-suite validation (rejecting floating suites like `stable` / `testing`), `--dry-run` default, and `--apply` persistence.
- `wrap-and-sort` — Deduplicates and sorts comma-separated dependency fields (`Build-Depends`, `Depends`, `Recommends`, `Suggests`) with `${...}` substvars ordered last.
- `licensecheck` — Walks source trees safely (blocking `..` traversal) and classifies SPDX / license headers (`GPL-3.0-or-later`, `GPL-2.0`, `Apache-2.0`, `BSD-3-Clause`, `MIT`).
- `debclean` — Scans and optionally removes transient build artifacts (`debian/tmp`, `.debhelper`, `*.substvars`, `*.debhelper.log`).
- `uscan` — Parses `version=4` watch files and compares candidate version strings.
- `debuild` — Plans the unified `debclean` -> `wrap-and-sort` -> `licensecheck` -> `sigmaos-dpkg-dev buildpackage` QA pipeline.

## Verification

- `cargo fmt --check` — passing
- `cargo clippy --offline --all-targets -- -D warnings` — passing
- `cargo test --offline` — `6/6` AAA integration tests passing
