# Development Backlog & Runtime Evidence Specification

> **Governing Axiom**: A capability described in a design plan or an isolated unit test is not an operational operating system. SigmaOS enforces **evidence-based maturity tracking**: distinguishing between *Planned*, *Scaffold*, *Unit-Tested*, *QEMU-Tested*, and *Hardware-Tested*.

---

## 1. Prioritized Development Backlog (P0 – P3)

The following backlog is ordered strictly by runtime dependency. Higher-level desktop and ecosystem layers are gated until the foundational vertical slice executes with reproducible runtime proof.

| Priority | Track / Milestone | Scope & Deliverables | Objective Completion Evidence |
|:---:|:---|:---|:---|
| **P0** | **Trusted Status Baseline** | Reconcile status documents; eliminate duplicate TOML keys; enforce single source of truth across wiki and repo manifests. | `FEATURE_STATUS.toml` parses cleanly; every claim links to a test log or is explicitly labeled *Unverified*. |
| **P0** | **Bootable x86_64 Vertical Slice** | Unified bootloader (Limine/GRUB) handover, GDT/IDT init, early physical memory paging, serial console output, and transition to a minimal userspace shell. | Unattended QEMU boot test boots from clean build, prints to serial, and drops to an interactive shell prompt. |
| **P0** | **Safe Userspace Execution** | Ring 3 privilege transition, syscall entry/exit (`syscall`/`sysret`), page permission enforcement (W^X), static ELF loading, and process lifecycle (`fork`/`exec`/`exit`). | Statically compiled userland executable runs inside QEMU guest without executing in supervisor mode. |
| **P0** | **Storage & Filesystem Persistence** | VirtIO block I/O driver (`virtio-blk`), GPT partition discovery, VFS mount tree, and read/write file transactions. | Booted QEMU guest writes a file, syncs to virtual disk, reboots, and reads the identical file back. |
| **P0** | **Networking Subsystem** | VirtIO network driver (`virtio-net`), IRQ handling, DHCP client IP acquisition, loopback interface, and ICMP ping. | QEMU guest acquires an IP address via DHCP and successfully completes a documented ping check. |
| **P1** | **Automated CI/CD Verification** | Automated build, boot, syscall, storage, and networking smoke checks on every commit. | CI runners boot QEMU headlessly; pull requests with boot or test regressions are automatically blocked. |
| **P1** | **Package Management Core** | Package manifest schema, dependency SAT-solver, atomic installation, removal, signature verification, and transactional rollback. | Package manager installs, updates, and rolls back a test package inside a live QEMU session. |
| **P1** | **Installer & Disaster Recovery** | Automated disk partitioner, EFI system partition creation, root filesystem formatting, initramfs generation, and emergency rescue shell. | Clean VM disk installs SigmaOS unattended from ISO and boots into the installed disk without live media. |
| **P1** | **Driver Architecture** | Modular driver registration model, PCI device enumeration, MMIO mapping, and DMA buffer safety abstractions. | Drivers bind dynamically based on PCI vendor/device ID matches without hard-coded subsystem coupling. |
| **P1** | **Security & Access Control** | Landlock-inspired file sandboxing, capability masks, seccomp-style syscall filtering, and LSM enforcement hooks. | Verified guest tests prove allowed actions succeed while unprivileged/denied actions trigger `EPERM`. |
| **P2** | **Hardware Compatibility Matrix** | Bare-metal validation on verified reference machines (Intel/AMD x86_64); Wi-Fi, USB-HID, display acceleration, and power management. | Published hardware test report with hardware configuration, kernel logs, and validation checklist. |
| **P2** | **Stable Userland ABI** | Documented syscall table, basic POSIX/libc compatibility layer, dynamic linker, and signal handling. | Independent C and Rust userland binaries compile against SigmaOS headers and execute properly. |
| **P2** | **Curated Desktop Session** | Wayland display server, login greeter, session supervisor, status panel, app launcher, and system settings GUI. | Booting into desktop session launches display server, renders panel, accepts input, and launches apps. |
| **P2** | **Application Ecosystem** | Curated package repository: browser, text editor, terminal, media player, development toolchains. | Verified applications install cleanly from package repositories and pass functional tests. |
| **P3** | **Release & Long-Term Support** | Cryptographically signed release images, reproducible builds, changelog automation, and OTA update channels. | Production release candidate verifies Ed25519 signatures, applies updates, and recovers if an update fails. |

---

## 2. Evidence-Based Maturity Vocabulary

To prevent capability claims from exceeding runtime proof, all documentation and manifests across SigmaOS use standardized status tiers:

```
[Planned] ──► [Scaffold] ──► [Unit-Tested] ──► [QEMU-Tested] ──► [Hardware-Tested] ──► [Production]
```

1. **`Planned`**: Architecture specified in RFC or Wiki; no compilable code exists.
2. **`Scaffold`**: Types, traits, and interface contracts compiled; `cargo check --lib` passes with 0 warnings.
3. **`Unit-Tested`**: Deterministic in-memory unit tests passing (Arrange-Act-Assert pattern); mock I/O only.
4. **`QEMU-Tested`**: Subsystem operational inside an automated QEMU virtual machine test harness.
5. **`Hardware-Tested`**: Validated on real physical hardware with documented hardware test reports.
6. **`Production`**: Shipped in stable release, ABI frozen, covered by long-term security maintenance.

---

## 3. The Distro Competitor Operational Loop

A Linux distribution competitor requires continuous operational discipline, not merely feature creation:

```
    ┌────────────────────────────────────────────────────────┐
    │          THE SIGMAOS DISTRO OPERATIONAL LOOP           │
    └───────────────────────────┬────────────────────────────┘
                                │
   ┌─────────► BUILD ────────► TEST ────────► FIX ──────────┐
   │                                                        ▼
REPEAT                                                   PACKAGE
   ▲                                                        │
   │                                                        ▼
DOCUMENT ◄── MAINTAIN ◄── UPGRADE ◄── SUPPORT ◄── RELEASE ◄─┘
```

### Operational Rhythm & Cadences

- **Daily**:
  - Headless build of kernel, base system, and ISO.
  - Automated QEMU boot-to-shell smoke test.
  - Issue triage and regression patch verification.
- **Weekly**:
  - Rebuild package repository indexes and verify dependency SAT solving.
  - Clean virtual machine install/update/rollback validation.
  - Driver and networking regression checks.
- **Monthly**:
  - Release candidate ISO generation.
  - Hardware compatibility matrix validation against test fleet.
  - Security advisory audit and package updates.
- **Quarterly**:
  - Feature freeze and release QA cycle.
  - Roadmap reconciliation against runtime evidence.
  - Long-term support (LTS) maintenance branch alignment.

---

## 4. Repository Governance: Anti-Sprawl Rules

To eliminate the repository proliferation and naming drift that previously fragmented the project:

1. **Canonical Product Umbrella**: [`SigmaOS`](https://github.com/AaryanSinghChauhan09/SigmaOS) is the single source of truth for distribution integration, workspaces, and release manifests.
2. **Single Canonical Branch**: Only `main` (or `master` for wiki) exists. Feature branches are merged and immediately deleted.
3. **Strict Naming Standard**: All official component repositories use `SigmaOS-kebab-case` (e.g., `SigmaOS-boot`, `SigmaOS-installer`). Underscore variants (e.g., `_config`, `_widgets`) are strictly banned.
4. **Duplicate Merging Policy**: Any repository duplicating another subsystem is immediately merged into the canonical component and archived.
5. **Zero-Documentation on Code Branches**: All READMEs, guides, and specifications reside exclusively in `SigmaOS.wiki`.
