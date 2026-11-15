# 26 — System Utilities Development Plan

## Scope
Core userland utilities: `sigmash`, `sigmapkg`, `sigmanvim`, `sigmactl`, `sigmamon`.

## Milestones
| Milestone | Tool | Target |
|-----------|------|--------|
| M1 | sigmash POSIX shell | POSIX.1-2017 §2 conformance |
| M2 | sigmapkg pacman wrapper | AUR + arch repos |
| M3 | sigmactl systemd integration | unit file generator |
| M4 | sigmamon process monitor | /proc polling 1 Hz |
| M5 | sigmanvim config distribution | LazyVim baseline |

## Design Principles
- Single responsibility per binary
- Zero external runtime dependencies beyond libc
- Statically linked where possible (musl target)
