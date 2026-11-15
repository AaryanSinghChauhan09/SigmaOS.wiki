# SigmaOS Platform webview-deno — Architecture Plan

## Repository Context
- **Repo**: `SigmaOS-platform-webview-deno`
- **Group**: `sigmaos-platform` (Wave 4)
- **License**: GPL-3.0-or-later
- **Branch**: `main`

## Scope & Boundaries
webview-deno provides Deno runtime webview bindings. This component exposes a stable Rust FFI adapter
layer consumed by the SigmaOS compositor and application launcher.

## Architecture Tree
```
SigmaOS-platform-webview-deno/
├── src/
│   ├── lib.rs          # Public API surface (blackbox boundary)
│   ├── adapter.rs      # webview-deno ↔ SigmaOS bridge (composition layer)
│   ├── config.rs       # Declarative configuration structs
│   └── error.rs        # Fail-fast error taxonomy
├── tests/
│   └── integration_aaa.rs  # AAA integration tests
├── .github/workflows/ci.yml
├── Cargo.toml
└── README.md
```

## Principles Applied
- **Blackbox**: Public API hides internal webview-deno lifecycle details
- **Loose Coupling**: Adapter pattern decouples webview-deno API from SigmaOS internals
- **Fail-Fast**: Errors surface immediately at adapter boundary
- **Memory Safety**: 100% safe Rust; no `unsafe` blocks in public paths
- **KISS**: Minimal surface — only the integration points SigmaOS requires
- **DRY**: Shared `sigmaos-platform-core` crate for common adapter traits
- **AAA Testing**: All tests use Arrange-Act-Assert pattern with `_aaa` suffix

## Periodic Cadence
| Cadence | Activity |
|---------|----------|
| Weekly  | Upstream webview-deno version scan |
| Monthly | API compatibility audit |
| Quarterly | Performance benchmark vs. Wave 1 baselines |

## Dev Phases
1. **Phase 1** — Core adapter + CI skeleton
2. **Phase 2** — Wayland/X11 surface integration
3. **Phase 3** — SigmaOS theme propagation hooks
4. **Phase 4** — Plugin driver model conformance

## Missing Matrix
| Feature | Status | Priority |
|---------|--------|----------|
| Wayland native | ⬜ Planned | High |
| ARM64 cross-compile | ⬜ Planned | High |
| RISC-V support | ⬜ Planned | Medium |
| Theme hot-reload | ⬜ Planned | Low |

## 10 PR Sequence
1. `feat: scaffold Cargo workspace`
2. `feat: implement adapter trait`
3. `feat: add config parser`
4. `feat: fail-fast error taxonomy`
5. `test: AAA integration suite`
6. `ci: GitHub Actions workflow`
7. `feat: Wayland surface bridge`
8. `feat: ARM64/RISC-V cross-compile targets`
9. `feat: theme propagation hook`
10. `docs: API reference in wiki`

## Governance
- Maintainer: SigmaOS Project
- Do-cracy: Contributors who implement features gain commit rights
- Meritocracy: PRs judged on code quality, test coverage, and alignment with these principles
- All changes require passing CI before merge
