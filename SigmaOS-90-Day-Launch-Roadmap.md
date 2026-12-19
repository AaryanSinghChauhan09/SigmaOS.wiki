# SigmaOS 90-Day Launch Roadmap

This document outlines the structured 90-day plan to bring SigmaOS from multi-repository consolidation to a turnkey, daily-use sovereign desktop distribution ("Track 1: Product") alongside an experimental freestanding microkernel research track ("Track 2: Research").

---

## 1. Core Architecture Strategy (Dual-Track)

```mermaid
flowchart TD
    subgraph Track1 ["Track 1: SigmaOS Distribution (Product Track)"]
        direction TB
        ArchBase["Arch Linux Robust Base<br/>(Upstream Kernel, Systemd, Pacman)"]
        Omarchy["Omarchy Aesthetic Polish<br/>(Hyprland, Waybar, Wallust, Starship)"]
        MintEase["Linux Mint Usability & Recovery<br/>(Timeshift, Driver Mgr, Software Ctr)"]
        CraftSuite["Craft Creative & Office Suite<br/>(20+ Native Rust/GTK4 Creative Apps)"]
        ArchBase --> Omarchy
        Omarchy --> MintEase
        MintEase --> CraftSuite
    end

    subgraph Track2 ["Track 2: SigmaOS Kernel (Research Track)"]
        direction TB
        NoStd["#![no_std] Freestanding Microkernel"]
        Multiboot["Multiboot 1 / 2 ELF Header"]
        QemuSim["QEMU x86_64 Boot Target"]
        NoStd --> Multiboot
        Multiboot --> QemuSim
    end
```

- **Track 1: SigmaOS Distribution (Turnkey Daily Driver):**
  - **Foundation:** Tested, rock-solid Arch Linux rolling foundation with stable upstream hardware drivers.
  - **Aesthetics & UX:** Omarchy Linux visual polish with dynamic wallpaper color palette harmonization via Wallust, Waybar, Hyprland Wayland compositor, and Starship prompt.
  - **Usability & Stability:** Mint-like onboarding, Timeshift system snapshot/recovery, Bulky renamer, and Software Manager.
  - **Productivity:** Integrated Craft Creative Suite (20 tools across 3D, animation, art, CAD, design, sound, video, vector) and native office solutions.

- **Track 2: SigmaOS Kernel (Experimental Research):**
  - **Scope:** Clean-room `#![no_std]` Rust microkernel, strictly isolated from the daily-use distribution release cycle.
  - **Target:** x86_64 bare-metal / QEMU emulation with Multiboot2 ELF compliance.

---

## 2. 90-Day Phase Execution Plan

```mermaid
flowchart LR
    P1["Days 1–15:<br/>Scope & Baseline"] --> P2["Days 16–30:<br/>Bootable Image"]
    P2 --> P3["Days 31–45:<br/>Install & Recovery"]
    P3 --> P4["Days 46–60:<br/>Daily-Use Desktop"]
    P4 --> P5["Days 61–75:<br/>Package & Update"]
    P5 --> P6["Days 76–90:<br/>Hardening & GA 1.0"]
```

### Phase 1: Days 1–15 — Scope, Governance & CI Baseline
- **Dual-Track Governance:** Separate daily-use distribution milestones from research kernel experiments.
- **Repository Hygiene:**
  - Enforce single canonical branch: `main` across all repositories.
  - Audit and maintain **0 open Pull Requests**.
  - Migrate all non-code documentation (`.md`/`.txt`) off `main` and into the synchronized GitHub Wiki.
- **Fail-Fast CI:**
  - Eliminate all error-masking constructs (`|| true`) from Makefiles and build scripts.
  - Enforce `rustfmt` checks across all workspace crates (260+ modules).
  - Resolve 100% of Dependabot alerts (zero vulnerabilities policy).
- **Deliverables:** Approved scope matrix, honest `FEATURE_STATUS.toml`, strict zero-tolerance CI, and 100% clean Dependabot audit.

---

### Phase 2: Days 16–30 — Bootable Image & Core Runtime
- **Minimal Image Composition:**
  - Assemble minimal x86_64 Linux runtime with GRUB2 El Torito bootloader, initramfs, login environment, and diagnostic shell.
  - Automated ISO build pipeline (`make iso-stub` generating bootable `build/sigmaos-desktop-preview.iso`).
- **Smoke Testing:**
  - Standardized QEMU boot test target with retained serial logs.
  - Verify Multiboot kernel ELF header compliance and bare-metal UEFI boot image synthesis.
- **Deliverables:** Tested, bootable ISO image built reproducibly via documented commands.

---

### Phase 3: Days 31–45 — Guided Installation & System Recovery
- **Installation Pipeline:**
  - Guided installer (Calamares and automated text-mode installer) supporting UEFI and BIOS.
  - Explicit non-destructive partition guidance and safety checks before disk operations.
- **Recovery & Resilience:**
  - Integrated Timeshift snapshot triggers pre- and post-upgrade.
  - Dedicated "SigmaOS Recovery" boot menu entry booting into read-only rescue environment with chroot tooling and network diagnostics.
- **Deliverables:** Automated VM end-to-end test suite proving Install &rarr; Reboot &rarr; Login &rarr; Recovery workflow.

---

### Phase 4: Days 46–60 — Daily-Use Desktop Experience (Omarchy Aesthetic)
- **Desktop Environment Stack:**
  - Hyprland Wayland compositor with fluid 144Hz animation profiles.
  - Waybar status bar with battery, network, audio, and workspace monitoring widgets.
  - Dynamic palette harmonization via Wallust: automatically derives system-wide GTK/Qt/terminal color schemes from active wallpaper.
- **Persona Switcher:**
  - Turnkey runner supporting multiple visual workflows:
    - `./run.sh --omarchy` (Modern Wayland, dynamic palette, tiling window management)
    - `./run.sh --arch` (Minimalist terminal/workstation powerhouse)
    - `./run.sh --mint` (Traditional panel, floating windows, accessible onboarding)
- **Native Applications:**
  - Integrated `sigmaos` CLI and diagnostic runner (`sigmaos --doctor`).
  - Terminal emulator configured with Starship prompt, zoxide, and bat.
- **Deliverables:** Fully usable, themed, and hardware-accelerated desktop session.

---

### Phase 5: Days 61–75 — Package Management & Update Infrastructure
- **Package Delivery:**
  - Upstream Arch `pacman` binary repository integration with official mirror lists.
  - SigmaOS custom repository overlay for sovereign tools (`sigmaos-meta`, `sigmaos-desktop`, `craft-suite`).
- **Package Helpers:**
  - `sigpkg` lightweight package manager CLI for automated updates, dependency resolution, and sandbox builds.
  - Cryptographic signature verification (`pacman-key`) enabled by default.
- **Deliverables:** Dependable update and rollback mechanism with integrity verification and disk-space enforcement.

---

### Phase 6: Days 76–90 — Hardening, Craft Suite & 1.0 General Availability
- **Creative Suite Integration:**
  - Native deployment of the 20 Craft tools (3D, Animation, Art, CAD, Design, Film, Font, Sound, Vector, Word).
  - Office productivity suite integration (BetterOffice and GenOffice).
- **Hardening & Verification:**
  - Zero open PRs and clean single branch across entire component fleet.
  - Final QA on real hardware (AMD, Intel, NVIDIA graphics drivers verified).
- **Public 1.0 Launch:**
  - Official SigmaOS 1.0 ISO release, SHA-256 checksums, and signature manifests.
  - Complete documentation published across GitHub Wiki.
- **Deliverables:** General Availability release of SigmaOS 1.0.

---

## 3. Launch Verification Gates

| Phase | Milestone | Acceptance Criteria |
|---|---|---|
| **Phase 1** | Baseline & CI | 0 open PRs, single `main` branch, 0 Dependabot alerts, clean `cargo fmt`. |
| **Phase 2** | Bootable ISO | `build/sigmaos-desktop-preview.iso` generates cleanly and boots via GRUB2. |
| **Phase 3** | Guided Installer | VM install &rarr; reboot &rarr; user login cycle verified with zero errors. |
| **Phase 4** | Desktop Experience | Hyprland + Waybar + Wallust launch with 0 crashing logs; `./run.sh` succeeds. |
| **Phase 5** | Package Flow | `sigpkg update` updates system packages; signature check passes. |
| **Phase 6** | GA 1.0 Release | Full hardware test matrix passed; Craft suite launched; signed ISO published. |

---

## Phase 4 Addendum: Installing sigmaos-arch and omarchy-shell

### Installing `sigmaos-arch`

```bash
# From the SigmaOS-linux-arch repo
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-linux-arch
cd SigmaOS-linux-arch
cargo build --release
cp target/release/sigmaos-arch ~/.local/bin/
# verify
sigmaos-arch --version
sigmaos-arch doctor
```

### Installing `omarchy-shell`

```bash
# From the SigmaOS-linux-omarchy repo
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-linux-omarchy
cd SigmaOS-linux-omarchy
cargo build --release
cp target/release/omarchy-shell ~/.local/bin/
# verify
omarchy-shell theme list
omarchy-shell binds | head -20
```

### One-line install (via SigmaOS install.sh)

```bash
git clone https://github.com/AaryanSinghChauhan09/SigmaOS
cd SigmaOS
bash install.sh
# installs: sigmaos, sigpkg, pacman->sigpkg, sigmaos-arch, omarchy-shell
```

### Hyprland Session Setup

After running `install.sh` or `launch_arch_persona.sh`:

```bash
# Deploy Hyprland config
bash scripts/launch_arch_persona.sh
# This writes:
#   ~/.config/hypr/hyprland.conf   (full compositor config)
#   ~/.config/sigmaos/omarchy/hyprland/hyprland-binds.conf  (50+ keybinds)

# Then start Hyprland from TTY
Hyprland
```

### Key Bindings (Hyprland)

| Keybind | Action |
|---------|--------|
| `Super+Return` | Open terminal (foot) |
| `Super+Shift+Return` | Rofi app launcher |
| `Super+O` | Next Omarchy theme |
| `Super+Shift+O` | Omarchy menu |
| `Super+U` | Update (omarchy-shell update) |
| `Super+Ctrl+R` | Refresh desktop |
| `Super+Q` | Kill active window |
| `Super+F` | Fullscreen |
| `Super+L` | Lock screen (swaylock) |
| `Super+1-0` | Switch workspace |
| `Print` | Screenshot (region) |

## See Also

- [SigmaOS Home](Home)
