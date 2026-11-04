# Development Roadmap & Release Milestones

SigmaOS is developed through phased, staged maturity gates. Rather than expanding repository count or unverified wrappers, development is strictly architecture-driven: **building fewer, stronger components with strict contracts**.

This document specifies the authoritative **Quarterly Component Plan (Q1–Q4)**, the **7-Phase Strategic Roadmap (0–18 Months)**, the **90-Day Execution Sprints**, and the **Distro Readiness Reference Matrix** guiding SigmaOS from an architectural Alpha to a production-grade Linux distribution platform.

---

## 1. 17-Track Component-Based Quarterly Roadmap (Q1 – Q4)

**Core Assumptions**:
- **First Supported Architecture**: `x86_64` desktop and laptop workstations.
- **First Release Milestone**: Installable, bootable, updateable ISO with verifiable root filesystem.
- **Second Milestone**: Usable Wayland desktop session with core apps and package ecosystem.
- **Third Milestone**: Stable release workflow, reproducible builds, and community maintenance.

| Component / Subsystem | Q1 (Foundation) | Q2 (Boot + Install) | Q3 (Usability) | Q4 (Stability + Release) |
|:---|:---|:---|:---|:---|
| **1. Product Architecture & Repo Consolidation** | Freeze repo sprawl; choose `SigmaOS` as canonical consolidation umbrella; archive non-essential repos | Consolidate modules into core/boot/installer/packages/desktop/drivers/docs | Split packages into real subsystems with typed `COMPONENT.toml` and owners | Formalize governance, maintainers, milestones, and contribution policies |
| **2. Boot Chain & ISO** | Define boot target, supported CPU architecture, bootloader strategy | Build bootable ISO with GRUB/Limine/systemd-boot path; test live session | Add recovery entry, rollback boot path, safe boot fallback | Add signed ISO verification, update image generation, release artifacts |
| **3. Kernel & Init** | Define kernel baseline and hardware target | Stabilize kernel config, boot process, init system selection | Make init service startup reliable; add system startup health checks | Harden kernel config for laptops/desktops; add security defaults and boot diagnostics |
| **4. Filesystem & Storage** | Choose root FS and boot FS layout; define partitioning scheme | Implement install partitioning; support ext4/XFS/Btrfs options | Add snapshots, rollback, recovery partition, mount checks | Add fs checks, backups, snapshots, and repair workflow |
| **5. Installer** | Define install flow and default disk layout | Build graphical and CLI installer for x86_64 desktop | Add encrypted install, swap, LUKS support, recovery mode | Add support for upgrades, reinstall, and post-install validation |
| **6. Package Manager & Repo** | Define package format, metadata, repo layout, dependency rules | Implement repo index generation, package install/remove/update flow | Add package signing, mirror support, package groups, offline metadata | Add rolling/stable/test channels, repo health checks, caching |
| **7. Update System & Rollback** | Design update schema and transaction model | Implement upgrade path, package verification, rollback plan | Add system snapshots, update history, safe rollback from failed upgrades | Add release channel policies and upgrade notes |
| **8. Hardware Support** | Choose target hardware class and test matrix | Build GPU/CPU/audio/network drivers baseline | Integrate Wi-Fi, Bluetooth, touchpad, suspend/resume, storage support | Expand support to multiple laptop/desktop profiles and maintain compatibility list |
| **9. Graphics / Compositor / DE** | Pick default desktop environment or minimal DE | Build working compositor and login manager | Add basic theming, wallpaper, tray, notifications, launcher, file manager | Polish default experience and support multiple display layouts |
| **10. Networking & Audio** | Define default services and base stack | Get wired/wireless networking, audio output, volume controls working | Add printer/scanner, notifications, sound profiles, bluetooth pairing | Add VPN/Wi-Fi management, power profiles, better device detection |
| **11. Security Model** | Define user model, sudo, permissions, service defaults | Enable base hardening, secure defaults, user/group config | Add firewall defaults, secure boot readiness, AppArmor/SELinux options | Add CVE tracking, patch policy, signed updates, release security advisories |
| **12. Authentication & Sessions** | Choose login manager, PAM setup, user creation flow | Implement local user creation, session login, lock screen | Add multi-user basics, power actions, session restoration | Add login security policy, screen lock behavior, remote auth support |
| **13. Default Apps & Usability** | Pick minimal default app set: browser, terminal, file manager, settings | Integrate app launchers, file associations, search, settings panel | Add text editor, calculator, archive manager, media viewer, docs viewer | Add app store or curated package groups and installer presets |
| **14. Accessibility & Localization**| Define locale + keyboard layout strategy | Add basic keyboard layout, locale config, accessibility baseline | Add screen-reader support, high-contrast theme, focus navigation | Fully support multiple languages and accessibility workflows |
| **15. Recovery, Backup & Maintenance** | Define backup paths and recovery strategies | Add live recovery shell and repair tools | Add restore workflow, user backups, snapshots, rollback tools | Provide maintenance playbooks and disaster recovery docs |
| **16. CI, QA & Release Pipeline** | Set up build CI, smoke tests, static checks | Add ISO build job and VM smoke tests | Add installer tests, package tests, hardware regression testing | Define stable/test/nightly channels and release gates |
| **17. Documentation & Support** | Write install guide and project roadmap | Add architecture docs, troubleshooting guide, default app docs | Add release notes, upgrade guide, supported hardware list | Launch user support/issue workflows and maintenance documentation |

---

## 2. 90-Day Execution Sprints

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       90-DAY FOCUSED EXECUTION PLAN                         │
├──────────────────────────┬──────────────────────────┬───────────────────────┤
│ PHASE 1: DAYS 1–30       │ PHASE 2: DAYS 31–60      │ PHASE 3: DAYS 61–90   │
│ Stabilize the Product    │ Working ISO & Installer  │ Real Distro Functions │
│  - Freeze repo sprawl    │  - Bootable ISO build    │  - Package manager    │
│  - Single canonical repo │  - Test in QEMU VM       │  - Signed metadata    │
│  - x86_64 target spec    │  - Guided disk installer │  - System rollback    │
│  - Clean build guide     │  - Base package group    │  - Wayland desktop    │
│  - Prune non-core repos  │  - First-boot pipeline   │  - Core app bundle    │
└──────────────────────────┴──────────────────────────┴───────────────────────┘
```

### Phase 1 (Days 1–30): Stabilize the Product Foundation
- **Goals**: Halt component sprawl, establish `SigmaOS` as the single canonical consolidation umbrella, enforce zero `.md`/`.txt` discipline on code branches, and define standard build instructions.
- **Actions**:
  - Reconcile status records; eliminate duplicate TOML keys.
  - Require every active component to pass `cargo check --lib` and deterministic AAA unit tests.
  - Define primary target: `x86_64` desktop and laptop hardware.
- **Deliverables**: Clean consolidated repository tree, automated build check script, single source-of-truth status matrix.

### Phase 2 (Days 31–60): Working ISO & Install Flow
- **Goals**: Generate a reproducible bootable ISO image, boot inside QEMU, and execute an automated installation to virtual disk.
- **Actions**:
  - Implement Limine/GRUB boot configuration with kernel and initramfs handover.
  - Implement partition discovery and filesystem formatting in `SigmaOS-installer`.
  - Assemble squashfs live rootfs in `SigmaOS-live-iso`.
- **Deliverables**: Bootable ISO artifact, working installer wizard, verified post-install boot path.

### Phase 3 (Days 61–90): Real Distro Functionality
- **Goals**: Implement package management transactions, safe update rollbacks, and a functioning Wayland desktop session.
- **Actions**:
  - Implement package indexing, dependency resolution, and atomic install/remove in `SigmaOS-package-manager`.
  - Implement Wayland compositor configuration and session management in `SigmaOS-window-manager` and `SigmaOS-desktop`.
  - Bundle minimal core applications: terminal, browser, file manager, text editor, settings center.
- **Deliverables**: First usable distribution release candidate, package update/rollback pipeline, responsive desktop environment.

---

## 3. Subsystem Readiness & Open-Source Reference Matrix

To ensure SigmaOS adheres to industry best practices, each subsystem is mapped to proven open-source reference implementations and tracked against objective readiness standards:

| Component Subsystem | Purpose & Scope | Current SigmaOS Status | Proven Upstream Reference | Notes & Requirements |
|:---|:---|:---:|:---|:---|
| **Kernel Core** | CPU scheduling, virtual memory, interrupt handling, syscall dispatch | Unit-Tested (`SigmaOS-kernel`) | Linux, Redox, FreeBSD | Preemptive scheduler, buddy allocator, 4-level paging; needs QEMU boot validation |
| **Bootloader** | Loads kernel and boot configuration from EFI/BIOS | Unit-Tested (`SigmaOS-boot`) | GRUB, Limine, systemd-boot | Standardized multiboot2 and EFI stub loader; requires live ISO integration |
| **Init & Supervisor** | PID 1 execution, service dependencies, cgroups | Unit-Tested (`SigmaOS-init`, `service-manager`) | systemd, OpenRC, runit | Dependency-ordered service startup, socket activation, watchdog heartbeats |
| **Filesystem & Storage**| On-disk block layouts, caching, VFS mount trees | Unit-Tested (`SigmaOS-core`, `system`) | ext4, Btrfs, ZFS, OpenZFS | Strict boundary checking, snapshot metadata, atomic write journals |
| **Installer** | Disk partitioning, bootloader install, user setup | Unit-Tested (`SigmaOS-installer`) | Calamares, Anaconda, Ubiquity | Guided CLI/GUI partition wizard, EFI partition setup, locale config |
| **Live Media / ISO** | Bootable live demonstration and installation environment | Scaffold (`SigmaOS-live-iso`) | Arch ISO, Fedora Live, Ubuntu Live | ISO 9660 mastering, squashfs live rootfs, RAM overlayfs mount |
| **Package Manager** | Package installation, dependency SAT solver, rollback | Unit-Tested (`SigmaOS-packages`, `apt`, `dpkg`) | APT, Pacman, DNF, APK | SAT-solver dependency resolution, transactional rollback, keyring validation |
| **Package Keyring** | Cryptographic package signing and trust verification | Unit-Tested (`SigmaOS-keyring`) | GnuPG, Sequoia PGP, signify | Ed25519 signature checks, key revocation lists, repo trust anchors |
| **Update Engine** | Automatic updates, delta downloads, rollback | Unit-Tested (`SigmaOS-update`) | OSTree, Snapper, dnf-system-upgrade | Atomic A/B root filesystem updates, health check rollbacks |
| **Hardware & Drivers** | Device enumeration, GPU/Wi-Fi/audio drivers | Unit-Tested (`SigmaOS-hardware`, `drivers`) | Linux Drivers, Mesa, PipeWire | PCI enumeration, USB-HID, DRM/KMS acceleration, ALSA/PipeWire routing |
| **Display & Session** | Wayland display manager, PAM authentication, seats | Unit-Tested (`SigmaOS-display-manager`, `session`) | SDDM, LightDM, GDM, greetd | PAM integration, session environment injection, seat assignment |
| **Desktop Shell** | Compositor, tiling/floating window manager, panel | Unit-Tested (`SigmaOS-desktop`, `wm`, `panel`) | Cinnamon, Hyprland, XFCE, wlroots | Wayland compositor, panel taskbar, applets, keyboard shortcuts |
| **Application Center** | Curated catalog, AppStream metadata, store GUI | Unit-Tested (`SigmaOS-app-center`, `launcher`) | GNOME Software, Discover, mintinstall | Fuzzy application search, AppStream metadata parser, category filters |
| **Security & Policy** | Capabilities, sandboxing, packet filtering firewall | Unit-Tested (`SigmaOS-security`, `policy`, `firewall`)| SELinux, AppArmor, nftables | nftables-based zone firewall, Landlock sandboxing, capability tokens |

---

## 4. Minimum Viable Distro (MVD) Milestone Checklist

SigmaOS is recognized as a complete operating system distribution when the following end-to-end criteria are satisfied on a clean test machine:

- [ ] **Clean Boot**: Boots from live ISO on `x86_64` hardware (UEFI and BIOS) into a functional live environment.
- [ ] **Clean Install**: Unattended or guided installer formats disk, installs system packages, configures bootloader, and reboots.
- [ ] **First Boot**: Boots from target storage into a login greeter or interactive shell without installation media.
- [ ] **Service Orchestration**: PID 1 starts core system daemons, mounts filesystems, and configures networking.
- [ ] **Network Connectivity**: Obtains IP address via DHCP over wired/wireless interfaces and completes outbound requests.
- [ ] **Package Management**: Installs, queries, updates, and removes packages from a signed repository with dependency validation.
- [ ] **Desktop Usability**: Launches Wayland display session; renders panel, application launcher, and runs core applications.
- [ ] **Atomic Rollback**: Recovers cleanly from a simulated package failure or aborted kernel update.
- [ ] **Self-Documented**: Clean installation and troubleshooting guides available in wiki without requiring code inspection.
