# SigmaOS Platform React-Native Master Architecture, Support Matrix, and Program Plan

> Part of the [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) multi-repository OS project.

## Repository Context and Scope

**Component**: `SigmaOS-platform-react-native`  
**Category**: `platform`  
**Repository**: `SigmaOS-platform-react-native`  
**Primary Language**: Rust  
**License**: GPL-3.0-or-later  

## Scope and Boundaries

Yoga flexbox layout style and native bridge

This component is a **single-responsibility** module following:
- **Separation of Concerns**: isolated from other OS subsystems
- **Single Branch per Repo**: only `main`; zero open PRs
- **Zero Stubs**: all logic is real domain implementation
- **AAA Tests**: all test functions follow Arrange-Act-Assert testing

## Architecture

```
SigmaOS-platform-react-native/
├── Cargo.toml          # crate metadata, GPL-3.0-or-later
├── src/
│   └── lib.rs          # domain implementation + #[cfg(test)] module
├── .github/
│   └── workflows/
│       └── ci.yml      # rustfmt + clippy + cargo test
├── .gitignore
└── README.md           # root README only (all docs in wiki)
```

## Periodic Task Cadence

| Cadence | Task |
|---------|------|
| Every PR | `cargo fmt --all -- --check`, `cargo clippy -- -D warnings`, `cargo test --all` |
| Weekly | Dependency audit (`cargo audit`) |
| Monthly | Upstream changelog review; bump semver if API changed |
| Quarterly | Architecture review; ensure no scope creep |

## Development Phases

### Phase 1 — Core Domain (Complete)
- [x] Initial Rust library with real domain logic
- [x] AAA-named test suite (all pass locally)
- [x] CI workflow (fmt + clippy + test)
- [x] PKGBUILD in `SigmaOS/pkgs/`
- [x] Entry in `ui/desktop/index.html` ROFI_APPS catalog

### Phase 2 — Hardening
- [ ] `cargo audit` clean (zero CVEs in dependency tree)
- [ ] Property-based tests with `proptest`
- [ ] Benchmark critical paths with `criterion`
- [ ] Cross-compile to `aarch64-unknown-linux-gnu` and `riscv64gc-unknown-linux-gnu`

### Phase 3 — Integration
- [ ] Wire into SigmaOS IPC handler subsystem
- [ ] Export stable C FFI header for integration with non-Rust components
- [ ] Add to `SigmaOS/tests/test_omarchy_parity.py` AAA verification suite

## Missing Components Matrix

| Feature | Status | Priority |
|---------|--------|----------|
| Core domain model | ✅ Done | P0 |
| AAA unit tests | ✅ Done | P0 |
| CI pipeline | ✅ Done | P0 |
| Property-based tests | 🔲 TODO | P1 |
| Benchmarks | 🔲 TODO | P2 |
| C FFI bindings | 🔲 TODO | P2 |
| WASM target | 🔲 TODO | P3 |

## Industry-Standard Rules

### Correctness Rules
- **Fail Fast**: return `Err(...)` on the first invalid invariant
- **Zero Undefined Behaviour**: no `unsafe` blocks without documented justification
- **Overflow Safety**: use `saturating_*` or checked arithmetic for all counter operations

### Security Rules
- **Least Privilege**: no capabilities requested beyond component scope
- **Input Validation**: validate all external inputs at the boundary
- **Dependency Minimisation**: zero runtime dependencies unless strictly necessary

### Rust-Specific Rules
- `#![deny(clippy::all)]` active on CI
- No `unwrap()` in library code (only in tests)
- `Default` impl via `derive` or explicit `fn default()`

### Testing Rules
- All test functions: `fn test_<what>_<condition>_aaa()`
- AAA comments required: `// Arrange`, `// Act`, `// Assert`
- Zero `#[ignore]` attributes

## First 10 PR Sequence

| PR# | Title | Description |
|-----|-------|-------------|
| 1 | `feat: initial domain implementation` | Core struct/enum/impl (merged) |
| 2 | `test: add property-based tests` | proptest coverage for invariants |
| 3 | `chore: cargo audit clean` | zero CVEs, pin yanked deps |
| 4 | `perf: add criterion benchmarks` | measure hot paths |
| 5 | `feat: cross-compile targets` | aarch64 + riscv64 CI matrix |
| 6 | `feat: C FFI header` | `cbindgen`-generated `.h` file |
| 7 | `docs: wiki page` | this document linked from repo |
| 8 | `refactor: split large modules` | maintain single-responsibility |
| 9 | `feat: WASM32 target` | `wasm32-unknown-unknown` build |
| 10 | `chore: semantic version bump` | `0.2.0` with API stability |

## Governance and Merge Policy

- **Single branch**: `main` only. Zero PRs ever open simultaneously.
- **Merge policy**: squash-merge, conventional commit message.
- **Reviewer**: AaryanSinghChauhan09 (do-ocracy — contributor earns merge rights by quality PRs).
- **Breaking changes**: bump minor version; document in wiki.
- **Wiki first**: all documentation goes here, never in `main` branch `.md` files.

## Verification

```bash
cd SigmaOS-platform-react-native
cargo fmt --all -- --check
cargo clippy -- -D warnings
cargo test --all
# All must pass before any push to main
```
