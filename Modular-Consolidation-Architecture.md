# Modular Architecture & Consolidation Blueprint

> **Engineering Principle**: The main repository (`SigmaOS`) exists solely to facilitate the consolidation, dependency resolution, integration testing, and release synthesis of multiple independent component repositories. It is not an unmaintainable monolith, but an architectural umbrella and integration platform.

---

## 1. The Consolidation Umbrella Pattern

SigmaOS enforces a **Hybrid Repository Strategy**:
- **One Architecture Authority (`SigmaOS`)**: Canonical system model, cross-crate workspace, component dependency graph, system integration smoke tests, and release manifests.
- **Many Isolated Component Repositories**: Each component is an independently buildable, independently testable, contract-driven crate or package.
- **Dedicated Documentation Authority (`SigmaOS.wiki`)**: All markdown and text documentation is centralized in the wiki to ensure code branches remain 100% free of documentation sprawl.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       SIGMAOS CONSOLIDATION UMBRELLA                        │
│                (System Synthesis, Integration, Release Locks)               │
└───────┬───────────────────────────────┬─────────────────────────────┬───────┘
        │                               │                             │
┌───────▼──────────────┐    ┌───────────▼────────────┐    ┌───────────▼───────────┐
│ TIER 0-1: CORE & OS  │    │ TIER 2-3: SEC & PKG    │    │ TIER 4-5: DESKTOP     │
│  - SigmaOS-kernel    │    │  - SigmaOS-security    │    │  - SigmaOS-desktop    │
│  - SigmaOS-core      │    │  - SigmaOS-firewall    │    │  - SigmaOS-session    │
│  - SigmaOS-boot      │    │  - SigmaOS-packages    │    │  - SigmaOS-panel      │
│  - SigmaOS-init      │    │  - SigmaOS-apt/dpkg    │    │  - SigmaOS-launcher   │
│  - SigmaOS-system    │    │  - SigmaOS-update      │    │  - SigmaOS-settings   │
└──────────────────────┘    └────────────────────────┘    └───────────────────────┘
```

---

## 2. Upstream Ecosystem Inspirations & Separation of Concerns

SigmaOS draws inspiration from mature distributions and desktop platforms, extracting their key architectural patterns into dedicated, modular component repositories rather than copying code blindly:

### Linux Mint Lineage
- **`Sigma` / `SigmaOS-main`**: Inspired by `mintsystem` — CPU governors, sysctl memory tuning, background adjustments.
- **`SigmaOS-drivers`**: Inspired by `mintdrivers` & `ubuntu-drivers-common` — automated proprietary/open driver detection and installation.
- **`SigmaOS-LAN-fileshare`**: Inspired by `warpinator` & `owly` — zero-configuration local network encrypted file sharing.
- **`SigmaOS-renamer-bulk`**: Inspired by `bulky` — multi-file regex and pattern renaming.
- **`SigmaOS-thingy`**: Inspired by `thingy` — quick document library and file organizer.
- **`SigmaOS-stream`**: Inspired by `hypnotix` — IPTV and radio streaming engine.
- **`SigmaOS-greeter`**: Inspired by `slick-greeter` — clean Wayland/X11 display manager greeter.
- **`SigmaOS-software-manager`**: Inspired by `mintinstall` — curated GUI application installer.
- **`SigmaOS-update`**: Inspired by `mintupdate` — safety-tiered update manager with automated snapshot verification.

### Omarchy Linux Lineage
- **`SigmaOS-dots-configuration`**: Inspired by `omadots` — unified dotfiles and declarative user environment configuration.
- **`SigmaOS-setup`**: Inspired by `omamac` / `omakub` — automated post-install setup orchestrator.
- **`SigmaOS-screen-shot`**: Inspired by `omasnap` — fast interactive desktop screen capture and annotation.
- **`SigmaOS-file-manager-system`**: Inspired by `omafind` & `nemo` — fast fuzzy file searching and deep file management.
- **`SigmaOS-file-writer`**: Inspired by `omawrite` — distraction-free markdown and note authoring.
- **`SigmaOS-theming-native`**: Inspired by `aether` — cohesive palette generation and terminal/GUI synchronization.
- **`SigmaOS-quickshell`**: Inspired by `quickshell` — reactive, QML/Wayland native desktop widget runtime.
- **`SigmaOS-wallpaper-engine`**: Inspired by `owe` — animated and dynamic wallpaper compositor bridge.

### Craft Suite Inspirations
- Modular domain-specific creative components: `Craft-3D`, `Craft-Ani`, `Craft-Art`, `Craft-CAD`, `Craft-CraftLibs`, `Craft-Deck`, `Craft-Design`, `Craft-Effect`, `Craft-Fig`, `Craft-Film`, `Craft-Font`, `Craft-Grid`, `Craft-Light`, `Craft-PDF`, `Craft-Photo`, `Craft-Print`, `Craft-Sound`, `Craft-Vector`, `Craft-Voice`, `Craft-Word`.

### Distro Compatibility Matrix
- Universal package translation and execution layers: `LINUX-Arch` (pacman/AUR semantics), `LINUX-Debian` (APT/dpkg runtime), `LINUX-Fedora` (RPM/ostree patterns), `LINUX-Gentoo` (source compilation profiles), `LINUX-Qubes` (compartmentalized domain security), `BSD-FreeBSD` (capsicum sandboxing & jails).

---

## 3. Strict Component Contract: `COMPONENT.toml`

Every component repository must declare its architectural boundary via `COMPONENT.toml`:

```toml
[component]
name = "sigmaos-subsystem"
tier = 3                          # 0=Kernel/Core, 1=Boot/Init, 2=Security/HW, 3=Package, 4=Install, 5=Desktop
subsystem = "packages"
maturity = "alpha"                # planned | scaffold | prototype | alpha | beta | stable
license = "GPL-2.0-or-later"
description = "APT-compatible package resolver and transaction engine"

[interfaces]
exported = ["PackageManager", "TransactionEngine", "DependencyResolver"]

[dependencies]
tier_deps = ["sigmaos-core", "sigmaos-security"]

[testing]
unit_tests = true                 # Minimum 80% coverage; deterministic AAA tests
integration_tests = true          # Mocked IPC & file transactions
smoke_tests = true                # Verified in isolated container
```

---

## 4. Governed Lifecycle: From Scaffold to Production

| Stage | Requirements | In Live OS? |
|:---|:---|:---:|
| **Planned** | Contract defined in `COMPONENT.toml`, interface specifications documented in Wiki. | ❌ No |
| **Scaffold** | Rust crate with typed traits, mock returns, `cargo check --lib` passes with 0 warnings. | ❌ No |
| **Prototype**| Basic implementation, in-memory mocks, 5+ deterministic unit tests. | ❌ No |
| **Alpha**    | Real subsystem logic, error models, 15+ AAA unit tests, integration tests. | ⚠️ Opt-in |
| **Beta**     | Cross-tier integration verified, socket activation, stress tested. | ✅ Live preview |
| **Stable**   | Feature freeze, ABI stability, formal security audit, LTS support. | ✅ Production |

---

## 5. Summary of Branch & Documentation Governance

1. **Only ONE branch (`main`) per repository**: All feature branches and pull requests are merged immediately upon validation and their remote branches deleted.
2. **Zero `.md` and `.txt` files on code branches**: Code repositories contain only source code (`src/`), build scripts (`Cargo.toml`, `Makefile`), and typed manifests (`COMPONENT.toml`).
3. **All documentation belongs in `SigmaOS.wiki`**: Design specs, architectural plans, user guides, and post-mortems live exclusively in the central wiki.
