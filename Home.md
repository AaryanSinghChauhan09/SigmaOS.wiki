# SigmaOS Wiki

**SigmaOS** — Sovereign, AI-Native Operating System.

> Built on the principles of Linux Mint's reliability, Omarchy's elegance, and the UNIX philosophy.  
> Pure Rust kernel and userland. Memory-safe by construction. Atomic updates with instant rollback.

---

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Architecture](Architecture) | System design, layers, and components |
| [Development Stages](Development-Stages) | 6-stage bootable vertical slices toward a full OS |
| [Component Registry](Component-Registry) | All 164 SigmaOS sub-repositories |
| [Principles](Principles) | Engineering and design principles |
| [Contributing](Contributing) | How to contribute to SigmaOS |
| [Roadmap](Roadmap) | Short-, medium-, and long-term plans |
| [Omarchy-Inspired Improvement Program](SigmaOS-Omarchy-Inspired-Improvement-Program) | Evidence-gated desktop and repository improvements |
| [Installation](Installation) | QEMU development setup and future hardware install |
| [Signal-Handler](Signal-Handler) | Signal subsystem architecture and ABI |
| [Dispatcher](Dispatcher) | Syscall dispatcher design |

---

## What Is SigmaOS?

SigmaOS is a **general-purpose, pure Rust operating system** built around four strategic pillars:

1. **Memory-Safe Foundation** — Rust kernel and userland eliminating entire vulnerability classes.
2. **Atomic & Rollbackable Updates** — Generation-based, crash-consistent image and package updates with instant rollback.
3. **Capability-Based Security by Default** — `pledge`/`unveil`, Capsicum, Landlock, W^X, and KARL execution models.
4. **AI-Agent-Safe Operating Model** — Machine-readable interfaces (`FEATURE_STATUS.toml`, `CAPABILITY_MATRIX.toml`), strict test gates, and least-privilege scoping.

---

## Current Status

| Stage | Name | Status |
|-------|------|--------|
| Stage 1 | Boot to serial shell (QEMU x86_64) | 🔄 In Progress |
| Stage 2 | User-mode static ELF execution | 📋 Planned |
| Stage 3 | virtio block + filesystem | 📋 Planned |
| Stage 4 | virtio networking | 📋 Planned |
| Stage 5 | Package format + installer | 📋 Planned |
| Stage 6 | A/B update + rollback | 📋 Planned |

> See [Development Stages](Development-Stages) for full details on each stage.

---

## Repository Structure

SigmaOS is a **multi-repository ecosystem** with 164 specialized component repositories orbiting a central umbrella:

- **Central repo:** [AaryanSinghChauhan09/SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS)
- **Kernel:** [SigmaOS-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel)
- **All components:** [Component Registry](Component-Registry) (1,467 unique names across 1,578 registry declarations; audit baseline)

---

## Inspirations

| Inspiration | Contribution to SigmaOS |
|-------------|------------------------|
| **Linux Mint** | Desktop polish, update philosophy, installer UX |
| **Omarchy Linux** | Elegance, compositing, application defaults |
| **NixOS / Silverblue** | Atomic updates, rollback, reproducible builds |
| **OpenBSD** | Security-first defaults, pledge/unveil |
| **FreeBSD** | Capsicum capabilities, ZFS, jails |
| **Redox OS** | Pure Rust OS design patterns |

## Current improvement focus

The project is now prioritizing a small number of demonstrable vertical slices over
large parity claims. The [Omarchy-Inspired Improvement Program](SigmaOS-Omarchy-Inspired-Improvement-Program)
defines the first slices, their evidence requirements, and the repository-wide
operating model for the SigmaOS component ecosystem.

---

_This wiki is synchronized with [`SigmaOS/docs/`](https://github.com/AaryanSinghChauhan09/SigmaOS/tree/main/docs). Do not edit generated pages by hand — edit the source docs and regenerate._
