# Distro Parity & Gap Analysis: SigmaOS vs. Omarchy Linux

> **Executive Summary**: Omarchy is an immediately usable, curated Linux desktop setup built on top of a mature Arch Linux base. SigmaOS is an ambitious sovereign operating system architecture project. This document provides an honest, rigorous gap analysis and specifies the exact milestones required to transition SigmaOS from a platform architecture into a full-fledged, functioning operating system.

---

## 1. Structural and Practical Differences

| Dimension | Omarchy Linux | SigmaOS (Current State) | SigmaOS Parity Target |
|:---|:---|:---|:---|
| **Product Nature** | Curated desktop product experience on mature distro. | Sovereign OS architecture and platform blueprint. | Independent, layered sovereign distro platform. |
| **Bootability** | 100% bootable ISO, live session, installer. | Scaffolds verified; stub ISO flow; Phase 2 active. | Autonomous UEFI/BIOS ISO booting into Wayland shell. |
| **Package Management** | Leverages Arch `pacman` and AUR ecosystem. | Contract specs and APT/dpkg scaffolding in Tier 3. | Full ACID package manager (`sigma-pkg`) with rollback. |
| **Security Boundary** | Standard Linux kernel privileges and permissions. | Scaffolding for capability tokens and sandboxes. | Cryptographic Ed25519 keyring and Landlock sandbox. |
| **Desktop Usability** | Polished Hyprland, foot, waybar, wofi setup. | Tier 5 Wayland components in Alpha scaffold state. | Cohesive, distraction-free Wayland desktop environment. |
| **Code Scope** | Focused configuration, scripts, and curated tools. | 31 canonical repos, 1,600+ classified modules in Rust. | Hermetic, contract-driven, independently verified crates. |

---

## 2. The Nine Critical Gaps & How SigmaOS Closes Them

### Gap 1: Real Bootable ISO Flow vs. Stub Scripts
- **The Issue**: Early SigmaOS previews relied on minimal stub scripts (`build_stub_iso.sh`, `make iso-stub`) that could drop into a GRUB shell without reaching a full user space.
- **The Solution (Phase 2 Milestone)**:
  - Integration of `SigmaOS-boot` EFI stub loader with multiboot2 headers.
  - In-tree initramfs archive builder with early filesystem mounting (`/proc`, `/sys`, `/dev`).
  - True PID 1 init process (`SigmaOS-init`) adopting orphans and spawning `SigmaOS-service-manager`.
  - Automated QEMU headless boot smoke tests verifying boot completion without kernel panic.

### Gap 2: Production Readiness vs. Registry Sprawl
- **The Issue**: A huge `COMPONENTS.toml` registry with hundreds of declared components creates the illusion of breadth without operational depth.
- **The Solution (Engineering Charter)**:
  - Freezing new repository creation for 90 days.
  - Consolidating the active runtime into **31 Canonical Active Repositories**.
  - Enforcing `COMPONENT.toml` contracts with 100% passing unit tests before marking any crate active.

### Gap 3: Package System & Repository Synchronization
- **The Issue**: Omarchy succeeds because it inherits Arch Linux's vast repository network. An OS without a functioning package manager cannot be used as a general-purpose distro.
- **The Solution (Phase 3 Milestone)**:
  - Implement the `SigmaOS-dpkg` engine for low-level `.deb` archive unpacking and scriptlet execution.
  - Implement `SigmaOS-apt` for Debian/Ubuntu repository index parsing and mirror latency failover.
  - Deliver `SigmaOS-update` providing atomic A/B root updates and Btrfs snapshot rollbacks.

### Gap 4: Real Cryptographic Security Boundaries
- **The Issue**: Early documentation noted boot verification returned `VerifierUnavailable` without a real cryptographic backend.
- **The Solution (Phase 7 Milestone)**:
  - Cryptographic trust store in `SigmaOS-keyring` verifying Ed25519 and GPG package signatures.
  - UEFI Secure Boot chain validation verifying kernel integrity prior to execution.
  - Sandboxed execution of unprivileged services using Linux Landlock and seccomp filters in `SigmaOS-security`.

### Gap 5: Cohesive Desktop Usability
- **The Issue**: Omarchy provides an immediate keyboard-centric workflow (Hyprland + Waybar + Wofi + Ghostty). SigmaOS had multiple overlapping desktop declarations without a single default session.
- **The Solution (Phase 4 Milestone)**:
  - Deliver a unified desktop stack: `SigmaOS-display-manager` (greeter) $\rightarrow$ `SigmaOS-session-manager` $\rightarrow$ `SigmaOS-window-manager` (tiling/floating) $\rightarrow$ `SigmaOS-panel` + `SigmaOS-launcher`.
  - Keyboard-driven runner (`Super + Space`) indexing desktop files.
  - Cohesive light and dark elementary-style styling tokens in `SigmaOS-theme`.

### Gap 6: Hardware Detection & Driver Pipeline
- **The Issue**: Real distros must boot and run reliably across diverse laptops, GPUs, audio chipsets, and wireless network cards.
- **The Solution (Phase 5 Milestone)**:
  - Device topology discovery via sysfs/udev in `SigmaOS-hardware`.
  - Plug-in driver interfaces for block devices, network adapters, and display controllers in `SigmaOS-drivers`.
  - Out-of-the-box PipeWire audio pipeline and GPU acceleration profiles (Intel, AMD, Nvidia Prime).

### Gap 7: Centralized Configuration & Settings
- **The Issue**: Splitting configurations across dozens of loosely coupled repositories creates configuration drift and user frustration.
- **The Solution (SigmaOS System Foundation)**:
  - Standardized schema in `Sigma` (`sigma-adjustments`, `sigma-persona`, `sigma-system`).
  - Single control center GUI (`SigmaOS-settings`) managing displays, audio, networks, users, and power profiles.

### Gap 8: Guided Installation Experience
- **The Issue**: A distro must provide a reliable disk installation path from live media.
- **The Solution (Phase 3 Milestone)**:
  - Calamares-inspired guided disk installer (`SigmaOS-installer`) handling GPT partitioning, LUKS encryption, ESP creation, and base image extraction.
  - First-boot onboarding wizard (`SigmaOS-first-boot`) configuring users, timezones, and keyboard layouts.

### Gap 9: Release Engineering & Hardware QA
- **The Issue**: Delivering production-grade operating systems requires reproducible builds, release signing, and validation gates.
- **The Solution (Governance & QA)**:
  - Staged maturity gates: Alpha (scaffold & test pass) $\rightarrow$ Beta (bootable ISO & installer) $\rightarrow$ RC (hardware compatibility) $\rightarrow$ Stable LTS (5-year support).

---

## 3. Summary of Architectural Realization

SigmaOS honors the design strengths of Omarchy (curated opinionated defaults, keyboard-centric fluidity, and minimal base) while building an independent, sovereign operating system foundation:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SIGMAOS PARITY ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│ User Experience   : Curated, fluid Wayland desktop (Elementary + Omarchy)   │
│ Package Foundation: Debian/Ubuntu compatibility + Atomic A/B rollbacks      │
│ Security Model    : Capability tokens, Landlock sandboxing, Ed25519 keyring │
│ Kernel / Runtime  : Rust layered microkernel + minimal Linux supervisor     │
└─────────────────────────────────────────────────────────────────────────────┘
```
