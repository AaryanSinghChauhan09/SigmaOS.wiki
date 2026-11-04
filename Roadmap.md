# Roadmap & Release Milestones

SigmaOS is developed through phased, staged maturity gates. Rather than expanding repository count or unverified wrappers, development focuses on architecture, contract boundaries, and reproducible verification.

This roadmap details the completed foundation milestones, current active targets, and long-term release trajectory.

---

## Maturity Model & Phase Overview

```
Phase 0: Architecture & Multi-Repo Synthesis (✅ Complete)
  └── Establish 6-Tier DAG, COMPONENT.toml contracts, clean repo branches

Phase 1: Subsystem Validation & Unit Test Verification (✅ Complete)
  └── All 31 canonical repos pass unit test suites and `cargo check`

Phase 2: Core Subsystem Wiring & IPC Integration (🚧 Active Milestone)
  └── D-Bus/Varlink IPC protocols, socket activation, service supervisor DAG

Phase 3: Package System & Repository Infrastructure (Q1 2027)
  └── APT/dpkg mirror sync, transaction journal, cryptographic keyring

Phase 4: Live ISO Image & Calamares Installer (Q2 2027)
  └── Bootable hybrid UEFI/BIOS ISO with live SquashFS and installer wizard

Phase 5: Desktop Polish & Curated Ecosystem (Q3 2027)
  └── Elementary/Omarchy Wayland desktop, settings panel, app center

Phase 6: Production LTS & Self-Hosting (Q4 2027)
  └── SigmaOS builds SigmaOS; formal Long Term Support release
```

---

## Phase Details

### Phase 0 — Architecture & Multi-Repo Synthesis (Complete)
- **Goal**: Transition from a fragmented monorepo into a focused, principled multi-repo architecture.
- **Deliverables**:
  - Defined the **6-Tier Canonical Architecture** (Tiers 0 through 5).
  - Established the canonical **31 Active Repository Set**.
  - Cleaned redundant documentation branches across all repositories, centralizing all project documentation in `SigmaOS.wiki`.
  - Added declarative `COMPONENT.toml` contracts to every active repository.

### Phase 1 — Subsystem Validation & Scaffolding (Complete)
- **Goal**: Implement hermetic, deterministic unit tests for all active components.
- **Deliverables**:
  - Implemented core logic and data structures across all 31 repositories in Rust.
  - Zero compiler errors or warnings under `cargo check`.
  - Unit test suites implemented following Arrange-Act-Assert (AAA) conventions:
    - `SigmaOS-kernel` (10/10 tests pass)
    - `SigmaOS-core` (8/8 tests pass)
    - `SigmaOS-system` (10/10 tests pass)
    - `SigmaOS-security` (8/8 tests pass)
    - `SigmaOS-policy` (7/7 tests pass)
    - `SigmaOS-firewall` (7/7 tests pass)
    - `SigmaOS-hardware` (7/7 tests pass)
    - `SigmaOS-drivers` (7/7 tests pass)
    - `SigmaOS-package-manager` (7/7 tests pass)
    - `SigmaOS-dpkg` (7/7 tests pass)
    - `SigmaOS-keyring` (7/7 tests pass)
    - All remaining Tier 3, Tier 4, and Tier 5 test suites fully passing.

### Phase 2 — Core Subsystem Wiring & IPC Integration (Active Milestone)
- **Goal**: Wire the cross-tier IPC boundaries and service supervision.
- **Deliverables**:
  - Implement UNIX domain socket and D-Bus IPC message passing between daemons.
  - Connect `SigmaOS-service-manager` DAG resolution to `SigmaOS-init` PID 1 process.
  - Hook `SigmaOS-policy` access rules into `SigmaOS-security` sandbox filters.
  - Enable dynamic device hotplugging in `SigmaOS-hardware` with driver dispatch in `SigmaOS-drivers`.

### Phase 3 — Package System & Repository Infrastructure
- **Goal**: Establish a functional Debian/Ubuntu-compatible package runtime.
- **Deliverables**:
  - Complete `.deb` archive unpacking and maintainer script execution in `SigmaOS-dpkg`.
  - Repository index fetching and GPG signature verification in `SigmaOS-apt` and `SigmaOS-keyring`.
  - Atomic A/B root filesystem updates and Btrfs snapshot rollbacks in `SigmaOS-update`.
  - Build server infrastructure compiling canonical repositories into native packages.

### Phase 4 — Live ISO Image & Installer Delivery
- **Goal**: Produce bootable installation media bootable on physical hardware and virtual machines.
- **Deliverables**:
  - Automated ISO image builder in `SigmaOS-live-iso` assembling UEFI/BIOS bootable hybrid ISOs.
  - Graphical Calamares-style guided installer in `SigmaOS-installer`.
  - Post-installation first-boot onboarding wizard in `SigmaOS-first-boot`.

### Phase 5 — Desktop Polish & Curated Ecosystem
- **Goal**: Deliver a cohesive, distraction-free Wayland desktop experience.
- **Deliverables**:
  - Seamless desktop integration combining `SigmaOS-window-manager`, `SigmaOS-panel`, and `SigmaOS-launcher`.
  - Elementary-inspired light and dark theme styling in `SigmaOS-theme`.
  - Integrated settings control center in `SigmaOS-settings`.
  - Software discovery and one-click app installs in `SigmaOS-app-center`.

### Phase 6 — Production LTS & Self-Hosting
- **Goal**: Self-hosting operating system with long-term enterprise stability.
- **Deliverables**:
  - SigmaOS builds its own kernel, base libraries, and desktop components natively.
  - Strict ABI stability guarantees across Tier 0 and Tier 1 APIs.
  - Five-year Long Term Support (LTS) maintenance cycle.
