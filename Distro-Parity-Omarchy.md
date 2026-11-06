# Distro Parity & Gap Analysis: SigmaOS vs. Omarchy Linux

> **Executive Summary**: Omarchy is an opinionated, cohesive, and immediately usable desktop distribution built on top of a mature Arch Linux base. It combines Hyprland, Quickshell, curated dotfile conventions, a fast encrypted installer, a comprehensive manual, and a polished developer-focused application suite into a unified daily-driver product. SigmaOS is an ambitious sovereign operating system architecture project. This document provides an honest, rigorous gap analysis and specifies the exact milestones required to transition SigmaOS from an architectural platform into an integrated, cohesive desktop product.

---

## 1. Architectural & Product Comparison

| Dimension | SigmaOS (Current Baseline) | Omarchy Linux Desktop Product | SigmaOS Parity Target |
|:---|:---|:---|:---|
| **Product Nature** | Sovereign OS architecture and platform blueprint. | Curated, unified daily-driver desktop experience. | Autonomous sovereign desktop product with curated defaults. |
| **Product Maturity** | Kernel and distro layers are still being implemented. | Usable daily-driver distribution on modern hardware. | Fully functional desktop environment on physical laptops. |
| **Installation** | UEFI, partitioning, bootloader, and ISO in progress. | Working ISO installation with disk encryption and setup. | Fast automated installer with disk encryption & partitioning. |
| **Desktop Session** | Zenith compositor and shell services are prototypes. | Integrated Hyprland + Quickshell keyboard-first desktop. | Cohesive Wayland compositor and desktop shell session. |
| **Runtime Model** | Many separate repository plans and prototypes. | One cohesive system with coordinated shell, scripts, configs. | Unified desktop runtime coordinating all shell components. |
| **Configuration Model** | Declarative configuration architecture developing. | Clear user configuration under `~/.config`, dotfiles, themes. | Standardized declarative schemas in `~/.config/sigmaos`. |
| **Window Management** | Compositor, input, workspaces, and recovery in WIP. | Mature keyboard-first tiling Hyprland workflow. | Keyboard-driven tiling Wayland compositor with gesture support. |
| **Desktop Shell** | Panels, menus, notifications, and widgets in prototype. | Long-lived Quickshell-based shell with plugins and widgets. | Unified desktop shell managing bar, launcher, and notifications. |
| **Package Management** | `sigma-pkg` specifications and Tier 3 prototypes. | Arch `pacman` and AUR ecosystem plus Omarchy tooling. | Reliable binary package manager with transactional updates. |
| **Application Setup** | Default applications and integrations mostly planned. | Opinionated developer-focused apps, terminal, and launcher. | Curated application defaults (editor, terminal, browser, files). |
| **Hardware Support** | Partial x86_64 virtio, storage, WIP Wi-Fi/GPU/audio. | Full Linux/Arch hardware stack targeting modern laptops. | Out-of-the-box hardware enablement for audio, Wi-Fi, and GPU. |
| **Updates & Rollback** | Snapshot/rollback architecture designed in Tier 1. | Coordinated system configuration and package update flow. | Transactional atomic root updates with instant rollback. |
| **Documentation** | Large architectural planning corpus in wiki. | Practical manual covering install, configuration, and apps. | Practical, task-oriented user and administrator manual. |
| **Customization** | Broad ambitions across multiple design layers. | Working themes, keybindings, plugins, and hooks. | Clean plugin registry and modular theme switching system. |
| **First-Run Experience** | Not yet a complete end-to-end user journey. | Strong defaults and functional desktop immediately post-install. | Polished welcome screen with quick setup and onboarding. |
| **Scope Discipline** | Wide kernel, distro, desktop, and app ambitions. | Laser focus on delivering an exceptional desktop product. | Master one complete desktop profile before expanding scope. |

---

## 2. The Twelve Critical SigmaOS Gaps & How to Close Them

### Gap 1: Integrated Working Desktop Session
- **Challenge**: The compositor, login greeter, notification daemon, and panel run as uncoordinated prototypes.
- **Action**: Build `SigmaOS-desktop-session` to coordinate startup order, monitor configuration, audio routing, XDG portal integration, and session recovery.

### Gap 2: Production Installation Experience
- **Challenge**: Early previews lacked an integrated, automated installation flow on real hardware.
- **Action**: Deliver `SigmaOS-installer` with automated disk detection, LUKS encryption setup, EFI bootloader installation, and user account creation.

### Gap 3: Declarative Configuration System
- **Challenge**: User configurations are scattered across disparate files.
- **Action**: Build `SigmaOS-config` providing typed schemas for themes, keybindings, monitor layouts, workspaces, and user overrides stored in `~/.config/sigmaos/`.

### Gap 4: Unified Desktop Shell Runtime
- **Challenge**: Fragmented desktop UI processes consume excess memory and lack visual cohesion.
- **Action**: Build `SigmaOS-shell` providing a single, coordinated process handling the panel, application launcher, system notifications, workspace widgets, and system tray.

### Gap 5: Curated Application Defaults
- **Challenge**: A new user is greeted with a blank desktop with no pre-configured applications.
- **Action**: Package standard, high-quality developer defaults: terminal emulator (Foot/Ghostty/Alacritty), text editor (Neovim/LazyVim), file manager, browser, screenshot tool, and media player.

### Gap 6: Coordinated Package & Update Management
- **Challenge**: Incomplete package tools prevent safe system updates.
- **Action**: Deliver `SigmaOS-packages` and `SigmaOS-update` providing atomic transaction semantics, mirror synchronization, and automatic Btrfs/ZFS snapshot rollback.

### Gap 7: Laptop Hardware & Power Enablement
- **Challenge**: Real laptops suffer from missing touchpad gestures, battery drain, and display scaling issues.
- **Action**: Prioritize `SigmaOS-hardware` focusing on libinput gestures, dynamic display scaling (HiDPI), PipeWire audio switching, and power profile management.

### Gap 8: Practical, Tested User Manual
- **Challenge**: Architectural documentation does not tell an end user how to configure their display or connect to Wi-Fi.
- **Action**: Publish `SigmaOS-guide-user` in `SigmaOS.wiki`, structured as a practical, step-by-step handbook covering installation, daily navigation, shortcuts, and troubleshooting.

### Gap 9: Versioned Plugin & Extension Registry
- **Challenge**: Extending the shell requires hardcoding scripts.
- **Action**: Deliver `SigmaOS-plugin-registry` with a sandboxed extension API, capability-based permissions, and signed plugin discovery.

### Gap 10: Automated Release Assurance & Benchmarks
- **Challenge**: Regressions in desktop responsiveness go unnoticed.
- **Action**: Implement `SigmaOS-benchmark` running automated measurements of boot time, memory footprint, session startup latency, and input responsiveness.

### Gap 11: Scope Discipline & Core Focus
- **Challenge**: Attempting to implement dozens of niche creative apps before the basic desktop is solid.
- **Action**: Focus all desktop engineering on perfecting a single tier-1 desktop profile (`profile-desktop-standard`) before adding secondary applications.

### Gap 12: Clear Operating Identity
- **Challenge**: Ambiguity about whether SigmaOS is a standalone sovereign microkernel OS or an Arch-like Linux distribution.
- **Action**: Formulate a two-tier identity: a sovereign microkernel platform layered beneath a standard Linux-compatible desktop environment.

---

## 3. Ten-Repository Desktop Cohesion Architecture

```
SigmaOS Desktop Cohesion Ecosystem
├── SigmaOS-desktop-session    # Login greeter, compositor launcher, and session lifecycle
├── SigmaOS-shell              # Unified Wayland panel, launcher, notifications, and widgets
├── SigmaOS-config             # Declarative schema, dotfile manager, and theme engine
├── SigmaOS-installer          # Bootable ISO installer with disk encryption wizard
├── SigmaOS-packages           # Curated desktop package manifests and repository tools
├── SigmaOS-update             # Transactional desktop update agent with rollback hooks
├── SigmaOS-hardware           # Touchpad gestures, power profiles, audio, and display scaling
├── SigmaOS-guide-user         # Practical daily-driver user manual in SigmaOS.wiki
├── SigmaOS-plugin-registry    # Sandboxed shell extensions and applet marketplace
└── SigmaOS-benchmark          # Automated latency, memory, and startup benchmark harness
```

---

## 4. Phased Implementation Roadmap

```mermaid
flowchart LR
    O1["1. Bootable Base ISO"] --> O2["2. Fast Installer"]
    O2 --> O3["3. Desktop Session"]
    O3 --> O4["4. Declarative Config"]
    O4 --> O5["5. Package & Update Flow"]
    O5 --> O6["6. Hardware & Audio Tuning"]
    O6 --> O7["7. Plugins & App Defaults"]
    O7 --> O8["8. Polish & Benchmarks"]
```
