# Development Roadmap & Release Milestones

SigmaOS is developed through phased, staged maturity gates. Rather than expanding repository count or unverified wrappers, development is strictly architecture-driven: **building fewer, stronger components with strict contracts**.

This document specifies the authoritative **7-Phase Development Plan (0–18 Months)** guiding SigmaOS from an architectural Alpha to a production-grade Linux distribution platform.

---

## 7-Phase Strategic Roadmap Overview

```
Phase 1: Architecture Freeze & Core Selection (Months 0–2)  [✅ COMPLETED]
  └── Stop repo sprawl, prune branches, clear .md/.txt, establish COMPONENT.toml

Phase 2: Bootable Core OS (Months 2–5)                      [🚧 ACTIVE MILESTONE]
  └── UEFI/BIOS bootloader handover, kernel + initramfs, PID 1, QEMU boot test

Phase 3: Installable System & Package Foundation (Months 5–8)
  └── Calamares-style disk installer, APT/dpkg transactions, A/B atomic rollback

Phase 4: Desktop Shell & System Usability (Months 8–11)
  └── Wayland greeter, session manager, tiling WM, panel, launcher, settings GUI

Phase 5: Hardware, Network & OS Compatibility (Months 10–14)
  └── GPU acceleration, Wi-Fi/Bluetooth, PipeWire audio, Debian/Mint/Arch interop

Phase 6: App Ecosystem & Curated Productivity (Months 12–16)
  └── Browser, BetterOffice document suite, media player, app center catalog

Phase 7: Security, Trust & Release Maturity (Months 15–18)
  └── Ed25519 package signing, secure boot, Landlock sandboxing, production LTS
```

---

## Detailed Phase Execution Plans

### Phase 1: Architecture Freeze & Core Selection (Months 0–2) — ✅ COMPLETED
- **Goal**: Halt repository sprawl, eliminate duplicate abstractions, establish strict component boundaries, and synchronize documentation into the wiki.
- **Completed Actions**:
  - Defined the **6-Tier Canonical Architecture** and identified the **31 Canonical Active Repositories** plus umbrella repositories (`SigmaOS`, `Sigma`).
  - Merged all pending pull requests (#4349, #4350, #4351) on `SigmaOS`.
  - Deleted 136 redundant remote development branches; ensured only `main` exists.
  - Cleared all `.md` and `.txt` files from repository `main` branches and centralized them in `SigmaOS.wiki/docs/imported/`.
  - Deployed `COMPONENT.toml` contracts and verified deterministic unit test pass rates across all crates.
- **Principles Applied**: Architecture before features, Gall's Law, KISS, YAGNI, Boy Scout Rule, Optimise for deletion.

---

### Phase 2: Bootable Core OS (Months 2–5) — 🚧 ACTIVE MILESTONE
- **Goal**: Bring the system from firmware handover to a functional, supervised user-space shell in virtual machine (QEMU) and minimal hardware environments.
- **Required Repositories**:
  - `SigmaOS-kernel`, `SigmaOS-core`, `SigmaOS-boot`, `SigmaOS-init`, `SigmaOS-service-manager`, `SigmaOS-system`, `Sigma`.
- **Key Tasks**:
  - Implement Multiboot2 and UEFI PE/COFF handover protocols in `SigmaOS-boot`.
  - Wire kernel physical memory (buddy allocator) and virtual memory (4-level paging) initialization paths.
  - Setup early initramfs archive unpacking and mount orchestration (`/proc`, `/sys`, `/dev`).
  - Execute `SigmaOS-init` as PID 1 to spawn the service supervisor and allocate tty consoles.
  - Establish early kernel logging (`klog`) and emergency diagnostic shell.
- **Exit Criteria**:
  - SigmaOS builds a bootable ISO that boots cleanly in QEMU without panics.
  - PID 1 reaps zombie processes and starts supervised background services.
  - System logs diagnostic boot errors actionably.
- **Principles Applied**: Bootloader integration, Defensive programming, Fail-fast system, Layered design, Instrumentation, Least astonishment.

---

### Phase 3: Installable System & Package Foundation (Months 5–8)
- **Goal**: Make SigmaOS installable from live media to disk and manageable via an ACID package manager.
- **Required Repositories**:
  - `SigmaOS-installer`, `SigmaOS-live-iso`, `SigmaOS-first-boot`, `SigmaOS-packages`, `SigmaOS-package-manager`, `SigmaOS-apt`, `SigmaOS-dpkg`, `SigmaOS-update`, `SigmaOS-keyring`.
- **Key Tasks**:
  - Implement GPT disk partitioning, EFI System Partition (ESP) formatting, and Btrfs/Ext4 filesystem creation in `SigmaOS-installer`.
  - Build live hybrid ISO media using SquashFS compression and OverlayFS in `SigmaOS-live-iso`.
  - Create the post-install first-boot setup wizard (user accounts, sudo, timezone, keyboard).
  - Implement Debian `.deb` archive unpacking and dependency graph solving in `SigmaOS-dpkg` and `SigmaOS-packages`.
  - Implement atomic A/B root filesystem updates and Btrfs snapshot rollbacks in `SigmaOS-update`.
- **Exit Criteria**:
  - Live ISO boots, executes the installer, partitions disk, and writes bootloader.
  - Installed system boots independently from disk.
  - Package manager successfully installs, updates, and removes packages with transaction rollback on error.
- **Principles Applied**: Secure defaults, Software updating program, Stable APIs, Deterministic testing, Inventory integrity.

---

### Phase 4: Desktop Shell & System Usability (Months 8–11)
- **Goal**: Deliver a fluid, cohesive, elementary/Omarchy-inspired Wayland desktop environment suitable for daily productivity.
- **Required Repositories**:
  - `SigmaOS-display-manager`, `SigmaOS-session-manager`, `SigmaOS-desktop`, `SigmaOS-window-manager`, `SigmaOS-panel`, `SigmaOS-launcher`, `SigmaOS-settings`, `SigmaOS-theme`, `SigmaOS-notification`.
- **Key Tasks**:
  - Implement Wayland login greeter with PAM authentication in `SigmaOS-display-manager`.
  - Coordinate XDG session lifecycle and autostart entries in `SigmaOS-session-manager`.
  - Implement fluid Wayland tiling and floating window layout management in `SigmaOS-window-manager`.
  - Deliver desktop top panel with application launcher, window switcher, system tray, and status indicators.
  - Build keyboard-driven application launcher (`Super + Space`) indexing desktop files.
  - Implement unified system settings control center (Display, Audio, Wi-Fi, Users).
  - Enforce light/dark elementary-style styling tokens and typography in `SigmaOS-theme`.
- **Exit Criteria**:
  - User can log in graphically, launch applications, switch workspaces, adjust system settings, and receive desktop notifications without touching the command line.
- **Principles Applied**: Usability, Discoverability, Separation of concerns, Encapsulation, Least astonishment, Safe concurrency.

---

### Phase 5: Hardware, Network & OS Compatibility (Months 10–14)
- **Goal**: Ensure reliable operation on real consumer hardware and provide compatibility bridges for mainstream Linux ecosystems.
- **Required Repositories**:
  - `SigmaOS-hardware`, `SigmaOS-drivers`, `SigmaOS-firewall`, `SigmaOS-security`.
- **Key Tasks**:
  - Automated hardware discovery via udev and sysfs in `SigmaOS-hardware`.
  - GPU hardware acceleration drivers (AMD, Intel, Nvidia Prime) and display scaling.
  - NetworkManager integration, Wi-Fi configuration, and Bluetooth pairing.
  - Low-latency PipeWire / WirePlumber audio stack configuration.
  - Laptop power profiles, battery conservation, and ACPI suspend-to-RAM support.
  - Compatibility adapters for Debian/Ubuntu, Arch, and Linux Mint package flows.
- **Exit Criteria**:
  - Tested and operational on standard x86_64 and AArch64 hardware platforms.
  - Audio playback, network connectivity, and external displays work out of the box.
- **Principles Applied**: Portability, Direct device control, Modularity, Low-level control, Open standards and interoperability.

---

### Phase 6: App Ecosystem & Curated Productivity (Months 12–16)
- **Goal**: Provide a complete, cohesive suite of native applications for general users and developers.
- **Required Repositories**:
  - `SigmaOS-app-center`, `SigmaOS-apps`.
- **Key Tasks**:
  - Curated Software Center with one-click package and Flatpak installations.
  - High-performance GPU-accelerated terminal emulator (`foot`, `ghostty`, `alacritty`).
  - Native distraction-free text editor with syntax highlighting.
  - Fast, responsive desktop file manager with directory search and bookmarks.
  - BetterOffice / GenOffice document suite integration (Markdown, PDF, Documents, Spreadsheets).
  - Media player with hardware-accelerated video playback and PipeWire audio.
- **Exit Criteria**:
  - Out of the box, users can browse the web, edit documents, manage files, play media, and install new software.
- **Principles Applied**: User freedom and control, Software support program, Composition over inheritance, Stable public interfaces.

---

### Phase 7: Security, Trust & Release Maturity (Months 15–18)
- **Goal**: Harden the entire platform into a trustworthy, verified, reproducible operating system ready for enterprise and LTS release.
- **Required Repositories**:
  - `SigmaOS-security`, `SigmaOS-policy`, `SigmaOS-keyring`.
- **Key Tasks**:
  - Cryptographic package signing and repository verification using Ed25519 and GPG.
  - UEFI Secure Boot chain validation from shim to kernel.
  - Fine-grained capability tokens and Landlock/seccomp sandboxing for all userland daemons.
  - Default-deny firewall policies with zone-based connection tracking.
  - Reproducible build pipelines and automated cross-repo integration smoke testing.
  - Long Term Support (LTS) release branch freeze and maintenance guidelines.
- **Exit Criteria**:
  - Zero unverified software can be executed by default.
  - Automated CI verifies reproducible release artifacts.
  - Public security disclosure policy and vulnerability response SLAs active.
- **Principles Applied**: Secure defaults, Fail-fast, Memory safety, Process isolation, Security by design, Deterministic testing.

---

## Release Milestones Summary

| Milestone | Target Horizon | Primary Deliverable | Validation Gate |
|:---|:---:|:---|:---|
| **Alpha (v0.1)** | Month 2 | Scaffolded 6-tier architecture, contracts, unit tests passing. | `cargo check` and `cargo test` 100% pass across all 31 repos. [✅ COMPLETED] |
| **Alpha (v0.2)** | Month 5 | Bootable ISO image running in QEMU with PID 1 and service manager. | QEMU boot smoke test succeeds without kernel panic. |
| **Beta (v0.5)** | Month 8 | Installable OS with working disk partitioning and package manager. | Clean install from ISO to virtual disk; post-install boot succeeds. |
| **Beta (v0.8)** | Month 11 | Wayland desktop shell, panel, launcher, theme, and settings GUI. | Graphical login and multi-workspace desktop session stable. |
| **Release Candidate (RC)** | Month 14 | Hardware drivers, audio, Wi-Fi, and package compatibility layer. | Hardware validation across mainstream laptops and desktops. |
| **General Availability (v1.0 LTS)** | Month 18 | Production-hardened desktop distro with curated app ecosystem. | Full security audit, signed releases, reproducible builds. |
