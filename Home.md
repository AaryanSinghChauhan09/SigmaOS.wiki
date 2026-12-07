# SigmaOS — Sovereign Operating System

SigmaOS is an open-source operating system distribution and workstation environment organized around modular components, high-performance Wayland desktop sessions, and defensive storage tooling.

---

## Start Here

- [Defensive Installer and Storage Safety](Defensive-Installer-and-Storage-Safety.md) — Default `DRY_RUN=1` simulation, multi-flag authentication, active host root drive protection, and QEMU virtual disk testing guide.
- [Arch-Based Live ISO Specification](Arch-Based-Live-ISO-Specification.md) — Live media architecture, kernel modules, Wayland compositor, and packaging.
- [Component Fleet Implementation Status](Component-Fleet-Implementation-Status.md) — Complete audit of the 22 implemented pure `std` Rust repositories with passing unit test suites.
- [Sovereign Desktop Dotfiles](Sovereign-Desktop-Dotfiles.md) — Deploy Hyprland + Waybar + Wallust configs; keybind reference; `sigmaos-update` guide.
- [Launch Desktop Persona](Launch-Desktop-Persona.md) — `sigmaos-desktop` subcommand reference and architecture.
- [SigmaOS vs Arch & Omarchy Feature Matrix](SigmaOS-vs-Omarchy-Feature-Matrix.md) — Side-by-side capability comparison across all dimensions.
- [Post-Installation Setup](Post-Installation-Setup.md) — Enable systemd services, deploy dotfiles, set Fish shell, Wayland session entry.
- [Hyprland Desktop Environment](Hyprland-Desktop-Environment.md) — Ergonomic keybindings, multi-monitor HiDPI scaling, gestures, and dynamic theming.
- [Theming and Customization](Theming-and-Customization.md) — 8 curated themes, community theme installer, Wallust palette engine, dynamic wallpapers.
- [Developer Stacks and Toolchain](Developer-Stacks-and-Toolchain.md) — Mise polyglot runtimes, Docker containerization, Tmux, Lazygit, Node.js, Rails, Laravel.
- [Security and Encryption](Security-and-Encryption.md) — TPM2 hardware binding, PCR sealing, LUKS2 auto-unlock (`systemd-cryptenroll`), Secure Boot.
- [Quickshell Desktop Shell](Quickshell-Desktop-Shell.md) — Reactive QML status bar, widget framework, and Waybar orchestrator.
- [Omarchy CLI Compatibility](Omarchy-CLI-Compatibility.md) — Universal `omarchy` command set providing 100% drop-in parity.
- [Omarchy 4+ Parity & AI Agentic Architecture](Omarchy-4-Parity-and-Agentic-Features.md) — Coding agent launchers, AI subscription tracking, and crash diagnostics.
- [System CLI Tooling](System-CLI-Tooling.md) — Native shell utilities for updates, theming, wallpaper, package management, networking, and system diagnostics.
- [GUI Quick Start & Troubleshooting](GUI-Quick-Start-and-Troubleshooting.md) — GUI launch methods, troubleshooting, and font management.
- [Architecture](Architecture.md) — Component boundaries, IPC, and subsystem integration specifications.
- [Engineering Principles](Principles.md) — 100+ software engineering principles (Gall's Law, Defensive Programming, Zero Stubs).
- [90-Day Launch Roadmap](SigmaOS-90-Day-Launch-Roadmap.md) — 6-phase plan from consolidation to 1.0 General Availability.
- [Periodic Development Tasks](Periodic-Development-Tasks.md) — Maintenance checklists and verification gates.
- [Component Index](Components.md) — Generated index of registered components.
- [Fleet Status](Fleet-Status.md) — Current repository, branch, and registry audit.
- [Offline Web Office Suites](Offline-Web-Office-Suites.md) — Zero-CDN 8-app offline PWA (`SigmaOS-office-web`, `SigmaOS-office`, `SigmaOS-office-suites-complete`).
- [Future Plan: Linux & BSD Parity](Future-Plan-Linux-and-BSD-Parity.md) — Swappable OS stack, Linux/BSD fallback roadmap, and quota-staged components.
- [Engineering Principles & AI Agent Skills](Engineering-Principles-and-Skills.md) — Codified engineering, security, distro-parity, web-suite, and wiki-sync skills.

---

## Source of Truth

The [SigmaOS repository](https://github.com/AaryanSinghChauhan09/SigmaOS) maintains the component registry in `COMPONENTS.toml`. The registry records component names, repository URLs, categories, languages, visibility, declared dependencies, and interface definitions.

Each registered component has a dedicated repository and wiki page. Its linked repository owns implementation details, continuous integration tests, releases, and component-specific documentation.

---

## Distribution Architecture & Release Targets

1. **Track A: Arch-based Sovereign Live Desktop (Primary Target)**
   - Bootable live ISO profile (`iso/archiso/`, `scripts/build_archiso.sh`).
   - Standard Linux kernel and hardware drivers with PipeWire audio and NetworkManager.
   - Hyprland Wayland compositor with Waybar aesthetic panel and Wallust dynamic theming.
   - Defensive installer (`iso_root/installer/install.sh`, `sigmaos-install`) with automated dry-run validation.

2. **Track B: Standalone Microkernel Research (Experimental Long-Term Target)**
   - Freestanding `#![no_std]` Rust microkernel research (`src/kernel/`, `iso-build/kernel-stub.c`).
   - Kept isolated from the daily-driver desktop ISO to guarantee turnkey user stability.

---

## Repository and Branch Status

The SigmaOS umbrella repository uses `main` as its default branch, with zero open pull requests. The GitHub Wiki is maintained on its `master` branch, following GitHub Wiki conventions. All 22 active component sub-repositories are maintained on `main` with continuous integration test suites passing.
