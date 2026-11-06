# SigmaOS

> **A Principled, Sovereign, Modular Operating System & Linux Distribution Platform in Rust.**  
> Built on a layered microkernel design, strict component contracts, deterministic testing, and curated desktop ergonomics. Free and Open Source Software (FOSS), developed in the open.
>
> **Status (2026-11-04)**: 34/34 canonical repos synced ✅ · 477 total repos on GitHub · Wiki cleaned & updated

Welcome to the **SigmaOS Wiki**, the central architectural and operational documentation repository for SigmaOS. This wiki defines the canonical architecture, engineering principles, component registry, and ecosystem roadmap governing all repositories.

---

## What is SigmaOS?

SigmaOS is designed as a production-grade, maintainable Linux distribution platform and sovereign operating system stack. Rather than expanding an unmaintainable sprawl of disconnected repositories, SigmaOS is structured around:

1. **One Canonical Architecture**: A strictly enforced 6-tier architecture where dependencies flow strictly downward.
2. **Strict Component Boundaries**: A focused set of **34 canonical active repositories** (Tier 0–5), each with explicit `COMPONENT.toml` contracts, zero unmanaged cross-dependencies, and independent verification suites — plus 439 ecosystem repositories covering the full Linux Mint & Omarchy-inspired component landscape.
3. **Principled Engineering**: Rigorous adherence to systems design patterns — separation of mechanism and policy, memory safety, minimal kernel philosophy, fail-fast validation, and Arrange-Act-Assert deterministic testing.
4. **Elementary & Omarchy Inspired Ergonomics**: Combining the reliability of Debian/Ubuntu package workflows, the simplicity of Arch, the polished out-of-the-box user experience of ElementaryOS and Linux Mint, and the modern keyboard-centric fluidity of Omarchy.
5. **Evidence-Based Runtime Verification**: Strict adherence to the [P0–P3 Development Backlog](Backlog-and-Runtime-Evidence.md) — distinguishing *Planned*, *Scaffold*, *Unit-Tested*, *QEMU-Tested*, and *Hardware-Tested* to prevent claims from outpacing runtime execution proof.

---

## Canonical 6-Tier Architecture at a Glance

The entire platform is organized into six functional tiers. Each tier provides mechanism to the tiers above it and enforces policy locally without leaking details upwards.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ TIER 5 — DESKTOP SHELL & CURATED ECOSYSTEM                                  │
│ display-manager · session-manager · desktop · window-manager · panel        │
│ launcher · settings · theme · notification · app-center · apps              │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ depends on
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 4 — DISTRIBUTION & DEPLOYMENT                                          │
│ installer · live-iso · first-boot                                           │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ depends on
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 3 — PACKAGE SYSTEM & RUNTIME                                           │
│ packages · package-manager · apt · dpkg · update · keyring                  │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ depends on
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 2 — SECURITY & HARDWARE SUBSYSTEMS                                     │
│ security · policy · firewall · hardware · drivers                           │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ depends on
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 1 — BOOT, INIT & SYSTEM RUNTIME                                        │
│ boot · init · service-manager · system                                      │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ depends on
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 0 — KERNEL & CORE RUNTIME                                              │
│ kernel · core                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Pillars & Governing Principles

SigmaOS synthesizes decades of operating system insights across Unix, Linux, BSD, and modern systems research:

- **Minimal Kernel Philosophy**: The kernel (Tier 0) provides only irreducible mechanisms: memory management, scheduling, interrupt routing, and primitive capability enforcement. Filesystems, device drivers, and service orchestration live in user space.
- **Separation of Mechanism and Policy**: Mechanisms live in lower tiers; policy lives in higher tiers. The kernel scheduler enforces time-slice preemption; policy modules define priority strategies.
- **Contract-Based Component Isolation**: Every repository maintains an explicit `COMPONENT.toml` contract defining its tier, stability maturity, IPC protocols, and strict dependencies.
- **Defensive & Fail-Fast Validation**: Errors are caught at boundaries using strong Rust type safety, exhaustive error enums, and deterministic unit tests using Arrange-Act-Assert (AAA).
- **Consolidated Documentation**: Repositories contain clean, production-focused code; comprehensive architecture, guides, and specifications are centralized here in the SigmaOS Wiki.

---

## Quick Navigation

| Document | Description |
|:---|:---|
| **[Engineering Charter](Engineering-Charter.md)** | Core doctrine, hybrid repo model, strict repo taxonomy, readiness gates, and growth rules. |
| **[Architecture](Architecture.md)** | Deep architectural specification of all 6 tiers, IPC contracts, and execution paths. |
| **[Principles](Principles.md)** | Comprehensive catalog of engineering, software design, memory, and testing principles. |
| **[Components](Components.md)** | Complete registry of the canonical repositories with status, licenses, and scopes. |
| **[Inspirations & Ecosystem](Inspirations.md)** | Matrix mapping across Linux distros, BSDs, DOS/Kernels, Office suites, Databases, and Tools. |
| **[Distro Parity: Omarchy](Distro-Parity-Omarchy.md)** | Rigorous gap analysis between Omarchy desktop product vs. SigmaOS sovereign platform. |
| **[Office & Productivity](Ecosystem-Office.md)** | Modular document architecture modeled on LibreOffice, OnlyOffice, Calligra, and AbiWord. |
| **[Media & Workstation](Ecosystem-Media-and-Workstation.md)** | Multimedia pipeline (VLC, FFmpeg, PipeWire) & Linux Mint / Fedora operational blueprints. |
| **[Roadmap](Roadmap.md)** | Authoritative 7-Phase development roadmap (0–18 months) from Alpha to production LTS. |
| **[Getting Started](Getting-Started.md)** | Developer environment setup, cargo workspaces, building, and running test suites. |
| **[Security](Security.md)** | Capability-based security model, sandboxing, firewalling, and cryptographic verification. |
| **[Governance](Governance.md)** | Do-ocracy, RFC contribution flow, Boy Scout rule, and component ownership. |
| **[Backlog & Runtime Evidence](Backlog-and-Runtime-Evidence.md)** | P0–P3 prioritized backlog, evidence-based maturity vocabulary, and distro ops loop. |
| **[Distro Operations & Security Lifecycle](Distro-Operations-and-Security-Lifecycle.md)** | Daily/weekly/monthly/quarterly cadences, patch policy, update channels, and gap-closing table. |
| **[Application Compatibility Strategy](Application-Compatibility-and-Ecosystem-Strategy.md)** | 8-step native app roadmap, language runtime order, packaging pipeline, and compatibility dashboard. |
| **[AI & Developer Agent Architecture](AI-and-Developer-Agent-Architecture.md)** | 12-point AI foundation gaps, comparative platform matrix, 7-repo agent layout, and phase plan. |
| **[GenOffice Strategy](GenOffice-Strategy.md)** | Gap analysis, 10 key implementation gaps, and 15-repo layout for document, spreadsheet, slides, PDF, Markdown, and HTML suite. |
| **[Craft Creative Tools Strategy](Craft-Creative-Tools-Strategy.md)** | 10 platform gaps, 25-repo craft sub-layout, and packaging principles for 3D, art, CAD, film, sound, and vector tools. |
| **[BetterOffice & RDBMS Strategy](BetterOffice-and-RDBMS-Strategy.md)** | Collaborative office layer, RDBMS integration repos (PostgreSQL, DuckDB, Metabase, Superset), and tools reference matrix. |
| **[Kernel Architecture Comparative Analysis](Kernel-Architecture-Comparative-Analysis.md)** | In-depth parity analysis vs XNU, MINIX 3, GNU Hurd, and Linux; 10–12 key gaps per paradigm, multiserver layout, and 10-phase kernel roadmap. |
| **[Distro Parity: The BSD Family](Distro-Parity-BSD-Family.md)** | Parity analysis across FreeBSD, OpenBSD, DragonFly BSD, and GhostBSD; base-system cohesion, proactive security, HAMMER2, and desktop OpenZFS. |
| **[Distro Parity: Zorin OS](Distro-Parity-Zorin-OS.md)** | Beginner usability, Windows/macOS migration-first design, software store, desktop polish, and Lite profile. |
| **[Distro Parity: Whonix & Anonymity](Distro-Parity-Whonix-and-Privacy.md)** | Threat model, Gateway/Workstation network isolation, fail-closed mandatory routing, DNS/protocol leak tests, and disposable workspaces. |
| **[Distro Parity: Ubuntu & Enterprise](Distro-Parity-Ubuntu-and-Enterprise.md)** | Production readiness, cloud-init, server & cloud images, OCI container runtime, APT/signed repositories, and LTS security lifecycle. |
| **[Distro Parity: Slackware & Simplicity](Distro-Parity-Slackware-and-Simplicity.md)** | Simplicity, transparent pkgtools/tarball packages, plain-text administration, readable init, and rock-solid boot baseline. |
| **[Distro Parity: Rust for Linux & Kernel Safety](Distro-Parity-Linux-Rust-and-Kernel-Safety.md)** | Safe vs. unsafe kernel boundaries, explicit safety invariants, safe subsystem wrappers, and deterministic KUnit regression tests. |
| **[Distro Parity: Parrot OS & Security](Distro-Parity-Parrot-OS-and-Security.md)** | Home and Security profiles, live media with encrypted persistence, forensic no-mount mode, AnonSurf privacy shims, and security toolchain. |
| **[Distro Parity: Omarchy Linux](Distro-Parity-Omarchy.md)** | Daily-driver cohesion, Hyprland + Quickshell keyboard-first desktop, declarative `~/.config`, dotfile conventions, and plugin registry. |
| **[Distro Parity: Linux Mint & Usability](Distro-Parity-Linux-Mint-and-Desktop-Usability.md)** | Polished desktop usability, automated Driver Manager, Software Manager, Timeshift system snapshots, personal backup, and X-Apps integration. |
| **[Distro Parity: Kali Linux & Auditing](Distro-Parity-Kali-Linux-and-Security-Auditing.md)** | Penetration testing runtime, raw packet sockets, wireless injection, forensic no-mount mode, and curated security metapackages. |
| **[Distro Parity: Gentoo & Source Builds](Distro-Parity-Gentoo-and-Source-Customization.md)** | Portage-class dependency resolution and slots, declarative feature flags (USE-flag parity), stage-based bootstrap, and CPU microarchitecture tuning. |
| **[Distro Parity: Fedora & SELinux](Distro-Parity-Fedora-and-SELinux-Hardening.md)** | System-wide mandatory access control (SELinux parity), Bodhi-style testing promotion, pure Wayland/PipeWire defaults, and cloud-init images. |
| **[Distro Parity: elementary OS & HIG](Distro-Parity-elementary-OS-and-Design-Systems.md)** | Pantheon-class desktop cohesion, formal Human Interface Guidelines (HIG), sandboxed AppCenter distribution, and deep accessibility. |
| **[Distro Parity: Debian & Universal Foundation](Distro-Parity-Debian-and-Universal-Foundation.md)** | The "Universal Operating System" foundation, stable/testing/unstable release streams, multi-architecture buildd workers, and reproducible ISOs. |
