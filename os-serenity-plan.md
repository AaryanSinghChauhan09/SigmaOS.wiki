# SigmaOS SerenityOS Subsystem — Architecture Plan

## Repository Context
- **Repo**: `SigmaOS-os-serenity`
- **Group**: `sigmaos-os`
- **License**: GPL-3.0-or-later
- **Branch**: `main`

## Scope & Boundaries
SerenityOS provides Unix-like 90s aesthetic modern OS. This component exposes a stable Rust FFI and IPC adapter
layer integrated with the SigmaOS microkernel, user space, and compositor.

## Architecture Tree
```
SigmaOS-os-serenity/
├── src/
│   ├── lib.rs          # Public API surface (blackbox boundary)
│   ├── adapter.rs      # SerenityOS ↔ SigmaOS bridge (composition layer)
│   ├── config.rs       # Declarative configuration structs
│   └── error.rs        # Fail-fast error taxonomy
├── tests/
│   └── integration_aaa.rs  # AAA integration tests
├── .github/workflows/ci.yml
├── Cargo.toml
└── README.md
```

## Principles Applied
- **Blackbox**: Public API hides internal SerenityOS implementation details
- **Loose Coupling**: Adapter pattern decouples SerenityOS paradigms from SigmaOS core
- **Fail-Fast**: Errors surface immediately at domain boundary
- **Memory Safety**: 100% safe Rust; no `unsafe` blocks in public paths
- **KISS**: Minimal surface — only the integration points SigmaOS requires
- **DRY**: Shared `sigmaos-os-core` abstractions
- **AAA Testing**: All tests use Arrange-Act-Assert pattern with `_aaa` suffix

## Periodic Cadence
| Cadence | Activity |
|---------|----------|
| Weekly  | Upstream SerenityOS specification review |
| Monthly | ABI compatibility and security audit |
| Quarterly | Performance benchmark vs. native kernel targets |

## Dev Phases
1. **Phase 1** — Core adapter + CI skeleton
2. **Phase 2** — IPC and memory virtualization hooks
3. **Phase 3** — Driver and subsystem translation layer
4. **Phase 4** — Full application binary compatibility

## Missing Matrix
| Feature | Status | Priority |
|---------|--------|----------|
| Native Syscall Translation | ⬜ Planned | High |
| ARM64 / RISC-V Port | ⬜ Planned | High |
| Shared Memory IPC | ⬜ Planned | Medium |
| Capability Isolation | ⬜ Planned | Low |

## 10 PR Sequence
1. `feat: scaffold Cargo workspace`
2. `feat: implement adapter trait`
3. `feat: add config parser`
4. `feat: fail-fast error taxonomy`
5. `test: AAA integration suite`
6. `ci: GitHub Actions workflow`
7. `feat: syscall virtualization bridge`
8. `feat: multi-arch cross-compilation`
9. `feat: capability sandbox integration`
10. `docs: architecture reference in wiki`

## Governance
- Maintainer: SigmaOS Project
- Do-cracy: Contributors who implement features gain commit rights
- Meritocracy: PRs judged on code quality, test coverage, and alignment with these principles
- All changes require passing CI before merge
