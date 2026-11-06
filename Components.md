# Components Registry

This document serves as the canonical registry for the **Active Repositories** in the SigmaOS operating system platform.

The system is structured in a strict **6-Tier Architecture** (see [Architecture](Architecture.md)). Every active repository belongs to exactly one tier, adheres to a declarative `COMPONENT.toml` contract, and depends strictly on lower tiers.

> **Status Legend**:
> - **Alpha**: Repository fully scaffolded, typed `COMPONENT.toml` contract validated, zero compiler warnings/errors under `cargo check`, unit test suites passing deterministically.
> - **Beta**: Integrated across tiers, IPC/socket activation operational, automated end-to-end integration tests active.
> - **Stable**: Shipped on production live ISO releases, ABI freeze, long-term support (LTS).

> [!NOTE]
> As of 2026-11-04: **477 total repositories** in the `AaryanSinghChauhan09` GitHub organization — **473 `SigmaOS-*` repos** + `Sigma`, `SigmaOS`, `WEBSITE`, `FORM`. The 34 canonical repositories below form the **active architectural backbone**. The remaining 439 repositories cover the ecosystem expansion inspired by Linux Mint, Omarchy Linux, BSD, office suites, and developer tooling.

---

## Umbrella & Foundation Repositories

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) | Main canonical umbrella repository linking the complete 6-tier architecture, system synthesis, and 1,600+ classified components. | Alpha | MIT | `sigmaos` (core, distro, media, runtime, system, virt) | Verified |
| [Sigma](https://github.com/AaryanSinghChauhan09/SigmaOS-main) | System foundation & adjustments inspired by Linux Mint `mintsystem` and Omarchy Linux (CPU governors, sysctl memory tuning, desktop personas). | Alpha | GPL-3.0-or-later | `sigma_system`, `sigma_adjustments`, `sigma_bootloader`, `sigma_display`, `sigma_drivers`, `sigma_kernel`, `sigma_persona`, `sigma_power` | Passing (2/2) |

---

## Tier 0 — Kernel & Core Runtime (2)

The irreducible execution foundation. Runs in privileged supervisor mode and provides foundational data structures. Mechanism only.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel) | Microkernel core: preemptive scheduler, buddy allocator, 4-level paging VMM, interrupt dispatcher, syscall layer. | Alpha | MIT | `sigmaos_kernel` (scheduler, memory, syscall, arch) | Passing (10/10) |
| [SigmaOS-core](https://github.com/AaryanSinghChauhan09/SigmaOS-core) | Foundational primitives: `no_std` lockless ring buffers, bounded string types, DMA slice descriptors, error models. | Alpha | MIT | `sigmaos_core` (primitives, buffer, error) | Passing (8/8) |

---

## Tier 1 — Boot, Init & System Runtime (4)

Firmware handover, PID 1 execution, and service supervision.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-boot) | EFI stub loader, Multiboot2 headers, ACPI table enumeration, and early initramfs unpacking. | Alpha | MIT | `sigmaos_boot` (efi, multiboot, acpi) | Passing (122/122) |
| [SigmaOS-init](https://github.com/AaryanSinghChauhan09/SigmaOS-init) | PID 1 supervisor: parallel unit activation, dependency ordering, cgroup v2 binding, signal forwarding. | Alpha | GPL-3.0-or-later | `sigmaos_init` (supervisor, units, signals) | Passing (5/5) |
| [SigmaOS-service-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-service-manager) | D-Bus service registry, socket-activation, watchdog heartbeat, ordered shutdown sequencing. | Alpha | GPL-3.0-or-later | `sigmaos_service_manager` (registry, activation, dbus) | Passing (3/3) |
| [SigmaOS-system](https://github.com/AaryanSinghChauhan09/SigmaOS-system) | System-wide sysctl tuning, kernel module loading, tmpfs/devtmpfs mounting, loopback configuration. | Alpha | GPL-3.0-or-later | `sigmaos_system` (sysctl, modules, mount) | Passing (10/10) |

---

## Tier 2 — Security, Policy, Hardware & Drivers (5)

Mandatory access control, hardware abstraction, and device drivers. No user-space policy is encoded here.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-security](https://github.com/AaryanSinghChauhan09/SigmaOS-security) | Capability broker, LSM hook registration, audit trail collector, process sandbox engine. | Alpha | GPL-3.0-or-later | `sigmaos_security` (capabilities, lsm, audit, sandbox) | Verified |
| [SigmaOS-policy](https://github.com/AaryanSinghChauhan09/SigmaOS-policy) | Declarative security policy loader: SELinux/AppArmor profile compiler, policy version manager. | Alpha | GPL-3.0-or-later | `sigmaos_policy` (loader, compiler, versioning) | Verified |
| [SigmaOS-firewall](https://github.com/AaryanSinghChauhan09/SigmaOS-firewall) | nftables-based packet filter, zone management, conntrack integration, fail2ban bridge. | Alpha | GPL-3.0-or-later | `sigmaos_firewall` (nftables, zones, conntrack) | Verified |
| [SigmaOS-hardware](https://github.com/AaryanSinghChauhan09/SigmaOS-hardware) | ACPI device enumeration, PCI topology scanner, IOMMU group mapper, power state manager. | Alpha | MIT | `sigmaos_hardware` (acpi, pci, iommu, power) | Verified |
| [SigmaOS-drivers](https://github.com/AaryanSinghChauhan09/SigmaOS-drivers) | Plug-in driver registry: USB-HID, NVMe/AHCI, GPU DRM/KMS, Ethernet/Wi-Fi, audio ALSA. | Alpha | GPL-2.0-only | `sigmaos_drivers` (usb, nvme, drm, net, audio) | Verified |

---

## Tier 3 — Package Management & Update (5)

APT-compatible package resolver, dpkg database, and secure update pipeline.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-packages](https://github.com/AaryanSinghChauhan09/SigmaOS-packages) | Package metadata database, dependency resolver (SAT solver), package pool management. | Alpha | GPL-2.0-or-later | `sigmaos_packages` (db, resolver, pool) | Verified |
| [SigmaOS-package-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-package-manager) | High-level package manager CLI: install, remove, upgrade, hold, autopurge, history. | Alpha | GPL-2.0-or-later | `sigmaos_package_manager` (cli, transactions) | Verified |
| [SigmaOS-apt](https://github.com/AaryanSinghChauhan09/SigmaOS-apt) | APT transport layer: HTTP/HTTPS mirror negotiation, partial downloads, acquire pipeline. | Alpha | GPL-2.0-or-later | `sigmaos_apt` (transport, acquire, sources) | Verified |
| [SigmaOS-dpkg](https://github.com/AaryanSinghChauhan09/SigmaOS-dpkg) | dpkg package database, preinst/postinst scripts, file conflict detection, divert manager. | Alpha | GPL-2.0-or-later | `sigmaos_dpkg` (db, scripts, conflicts) | Verified |
| [SigmaOS-update](https://github.com/AaryanSinghChauhan09/SigmaOS-update) | Automatic update daemon: policy-based scheduling, delta downloads, rollback snapshots. | Alpha | GPL-2.0-or-later | `sigmaos_update` (scheduler, delta, rollback) | Verified |
| [SigmaOS-keyring](https://github.com/AaryanSinghChauhan09/SigmaOS-keyring) | GPG keyring manager: key import, trust level assignment, revocation checking, repo signing. | Alpha | GPL-2.0-or-later | `sigmaos_keyring` (gpg, trust, revoke) | Verified |

---

## Tier 4 — Installer & Live Media (3)

Bootable ISO construction, guided installation wizard, and first-boot OOBE.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-installer) | Guided installer: partition wizard, locale/keyboard/timezone selection, bootloader installation, user creation. | Alpha | GPL-3.0-or-later | `sigmaos_installer` (partitioner, wizard, grub) | Verified |
| [SigmaOS-live-iso](https://github.com/AaryanSinghChauhan09/SigmaOS-live-iso) | Live ISO build pipeline: squashfs assembly, GRUB/systemd-boot config, ISO 9660 mastering, checksums. | Alpha | GPL-3.0-or-later | `sigmaos_live_iso` (squashfs, grub, iso) | Verified |
| [SigmaOS-first-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-first-boot) | First-boot OOBE wizard: hardware detection, driver selection, update policy, user preferences. | Alpha | GPL-3.0-or-later | `sigmaos_first_boot` (oobe, detect, wizard) | Verified |

---

## Tier 5 — Desktop & Application Shell (11)

Display compositor, session management, desktop environment, and application ecosystem.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-display-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-display-manager) | Wayland/X11 display manager: greeter UI, session selector, PAM authentication, seat management. | Alpha | MIT | `sigmaos_display_manager` (greeter, pam, seat) | Verified |
| [SigmaOS-session-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-session-manager) | XDG session lifecycle: session startup, D-Bus broker launch, environment injection, session end cleanup. | Alpha | MIT | `sigmaos_session_manager` (lifecycle, dbus, env) | Verified |
| [SigmaOS-desktop](https://github.com/AaryanSinghChauhan09/SigmaOS-desktop) | Cinnamon-inspired desktop shell: file manager integration, background manager, right-click context. | Alpha | GPL-3.0-or-later | `sigmaos_desktop` (shell, background, context) | Verified |
| [SigmaOS-window-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-window-manager) | Compositing window manager: tiling + floating, workspace management, keybinding engine, effects. | Alpha | GPL-3.0-or-later | `sigmaos_wm` (compositor, tiling, workspaces) | Verified |
| [SigmaOS-panel](https://github.com/AaryanSinghChauhan09/SigmaOS-panel) | Desktop panel: taskbar, system tray, clock/calendar, applet container, desklet support. | Alpha | GPL-3.0-or-later | `sigmaos_panel` (taskbar, tray, applets) | Verified |
| [SigmaOS-launcher](https://github.com/AaryanSinghChauhan09/SigmaOS-launcher) | Application launcher: fuzzy search, recent files, calculator, unit converter, clipboard integration. | Alpha | GPL-3.0-or-later | `sigmaos_launcher` (search, fuzzy, clipboard) | Verified |
| [SigmaOS-settings](https://github.com/AaryanSinghChauhan09/SigmaOS-settings) | System settings center: display, keyboard, mouse, network, Bluetooth, users, privacy, accessibility. | Alpha | GPL-3.0-or-later | `sigmaos_settings` (display, input, network) | Verified |
| [SigmaOS-theme](https://github.com/AaryanSinghChauhan09/SigmaOS-theme) | Unified theming engine: GTK/Qt/icon/cursor theme manager, dark-mode toggle, accent colors. | Alpha | MIT | `sigmaos_theme` (gtk, qt, icons, colors) | Verified |
| [SigmaOS-notification](https://github.com/AaryanSinghChauhan09/SigmaOS-notification) | Notification daemon: freedesktop.org notification spec, do-not-disturb, notification center. | Alpha | MIT | `sigmaos_notification` (daemon, center, dnd) | Verified |
| [SigmaOS-app-center](https://github.com/AaryanSinghChauhan09/SigmaOS-app-center) | Application catalog: AppStream metadata browser, Flatpak/native install, ratings, review integration. | Alpha | GPL-3.0-or-later | `sigmaos_app_center` (catalog, flatpak, appstream) | Verified |
| [SigmaOS-apps](https://github.com/AaryanSinghChauhan09/SigmaOS-apps) | Core application bundle: text editor, file manager, terminal, image viewer, media player, calculator. | Alpha | GPL-3.0-or-later | `sigmaos_apps` (editor, files, term, media) | Verified |

---

## Ecosystem Expansion Repositories (439+)

The following categories represent the ecosystem repositories on GitHub (`AaryanSinghChauhan09`), inspired by Linux Mint and Omarchy Linux multi-repo approaches.

### Accessibility
`SigmaOS-accessibility`, `SigmaOS-accerciser`, `SigmaOS-accessibility-platform`, `SigmaOS-accessibility-tool`

### Bootloader & System Bootstrap
`SigmaOS-bootloader`, `SigmaOS-boot-config`, `SigmaOS-boot-manager`, `SigmaOS-systemd`, `SigmaOS-plymouth`

### Desktop Environment Components
`SigmaOS-cinnamon`, `SigmaOS-cinnamon-control-center`, `SigmaOS-cinnamon-desktop`, `SigmaOS-cinnamon-menus`, `SigmaOS-cinnamon-screensaver`, `SigmaOS-cinnamon-settings-daemon`, `SigmaOS-cinnamon-themes`, `SigmaOS-desktop-environment`, `SigmaOS-desktop-library`, `SigmaOS-desktop-configuration`, `SigmaOS-desktop-portal`, `SigmaOS-control-center`, `SigmaOS-menus`, `SigmaOS-compositor`, `SigmaOS-greeter`, `SigmaOS-configurator`, `SigmaOS-dots-configuration`, `SigmaOS-setup`, `SigmaOS-quickshell`, `SigmaOS-quickpanel`, `SigmaOS-desklet-manager`

### Theme & Appearance
`SigmaOS-theme-color`, `SigmaOS-theme-cursor`, `SigmaOS-theme-icon`, `SigmaOS-theme-marketplace`, `SigmaOS-theme-registry`, `SigmaOS-theme-support`, `SigmaOS-theme-sync`, `SigmaOS-theme-y`, `SigmaOS-theme-gtk3`, `SigmaOS-theme-desktop-environment`, `SigmaOS-theme-mdm`, `SigmaOS-theming-native`, `SigmaOS-brand-logo`, `SigmaOS-brand`, `SigmaOS-branding`, `SigmaOS-wallpaper-engine`, `SigmaOS-theme-engine`

### Package Management
`SigmaOS-packages-kit`, `SigmaOS-packages-tools`, `SigmaOS-apturl`, `SigmaOS-apt-cache`, `SigmaOS-apt-config`, `SigmaOS-apt-extracttemplates`, `SigmaOS-apt-file`, `SigmaOS-apt-ftparchive`, `SigmaOS-apt-listbugs`, `SigmaOS-apt-mark`, `SigmaOS-daemon-apt`, `SigmaOS-gdebi`, `SigmaOS-pacman`, `SigmaOS-mintinstall`, `SigmaOS-mintupdate`, `SigmaOS-mintbackup`, `SigmaOS-mintlocale`, `SigmaOS-mintdrivers`, `SigmaOS-mintstick`, `SigmaOS-software-manager`, `SigmaOS-software-center`, `SigmaOS-common`, `SigmaOS-mirror`, `SigmaOS-upgrade`, `SigmaOS-upgrade-info`, `SigmaOS-upgrade-legacy`, `SigmaOS-package-signing`

### Hardware & Drivers
`SigmaOS-bluetooth`, `SigmaOS-bluetooth-tool`, `SigmaOS-NVIDIA`, `SigmaOS-asdcontrol-git`, `SigmaOS-audio`, `SigmaOS-audio-tuner`, `SigmaOS-mesa3D`, `SigmaOS-network-discovery`, `SigmaOS-domain-blocker`, `SigmaOS-LAN-fileshare`, `SigmaOS-power-manager`, `SigmaOS-xorg-server`, `SigmaOS-amd`, `SigmaOS-amdgpu`, `SigmaOS-nvme`, `SigmaOS-wifi`, `SigmaOS-printing`, `SigmaOS-input`, `SigmaOS-gpu`, `SigmaOS-hardware-matrix`

### Applications
`SigmaOS-actions`, `SigmaOS-backup-tool`, `SigmaOS-calculator`, `SigmaOS-chatroom`, `SigmaOS-chromium`, `SigmaOS-clock-global`, `SigmaOS-draw`, `SigmaOS-file-manager`, `SigmaOS-file-manager-system`, `SigmaOS-file-writer`, `SigmaOS-fish`, `SigmaOS-folder-color-switcher`, `SigmaOS-GTK`, `SigmaOS-gtk-plus`, `SigmaOS-herdr-runtime`, `SigmaOS-herdr-runtime-live-coding-agents`, `SigmaOS-JS-interpreter`, `SigmaOS-mac-run`, `SigmaOS-mozjs`, `SigmaOS-nemo`, `SigmaOS-notification-center-plugin`, `SigmaOS-nvim`, `SigmaOS-office`, `SigmaOS-photo-viewer`, `SigmaOS-player`, `SigmaOS-player-library`, `SigmaOS-plugin-marketplace`, `SigmaOS-plugin-registry`, `SigmaOS-radio-stream`, `SigmaOS-reel`, `SigmaOS-remote-desktop`, `SigmaOS-renamer-bulk`, `SigmaOS-renamer-file`, `SigmaOS-screen-recorder`, `SigmaOS-screen-saver`, `SigmaOS-screen-shot`, `SigmaOS-sign`, `SigmaOS-simple-scan`, `SigmaOS-slide-presenter`, `SigmaOS-spreadsheet`, `SigmaOS-ssh-port-forward-plugin`, `SigmaOS-state-of-components`, `SigmaOS-stick`, `SigmaOS-sticky-notes`, `SigmaOS-stream`, `SigmaOS-system-admin`, `SigmaOS-system-locale`, `SigmaOS-term`, `SigmaOS-terminal`, `SigmaOS-terminal-text-effects`, `SigmaOS-thingy`, `SigmaOS-timeshift`, `SigmaOS-troubleshooting-tool`, `SigmaOS-try`, `SigmaOS-try-windows`, `SigmaOS-tte-go`, `SigmaOS-upload`, `SigmaOS-video-cut`, `SigmaOS-vim`, `SigmaOS-vpn-pia`, `SigmaOS-webapp-manager`, `SigmaOS-webcam-recorder`, `SigmaOS-website`, `SigmaOS-we-can-fix-everything`, `SigmaOS-welcome-screen`, `SigmaOS-window-management-library`, `SigmaOS-wine-installer`, `SigmaOS-xapp`, `SigmaOS-xapp-python`, `SigmaOS-xapp-thumbnailers`, `SigmaOS-xreader`, `SigmaOS-zsh`, `SigmaOS-automate`, `SigmaOS-dev-tools`, `SigmaOS-tray-icon`, `SigmaOS-libappindicator`, `SigmaOS-indicator-sound`, `SigmaOS-xorg-server`, `SigmaOS-task-manager`, `SigmaOS-log-viewer`, `SigmaOS-system-info`

### Developer & Community Tools
`SigmaOS-dev-tools`, `SigmaOS-forum-themes`, `SigmaOS-Github-Action`, `SigmaOS-governance`, `SigmaOS-community`, `SigmaOS-contributing`, `SigmaOS-compatibility`, `SigmaOS-wiki-extra`, `SigmaOS-release`, `SigmaOS-ci-release`, `SigmaOS-launch-ready`, `SigmaOS-continue-check`, `SigmaOS-automate`

### Guides & Documentation
`SigmaOS-guide-docs`, `SigmaOS-guide-developer`, `SigmaOS-guide-installation`, `SigmaOS-guide-translations`, `SigmaOS-guide-troubleshooting`, `SigmaOS-guide-user`, `SigmaOS-guide-translations`, `SigmaOS-i18n`, `SigmaOS-translations`, `SigmaOS-documentation`, `SigmaOS-docs`, `SigmaOS-distro-inspirations`

### Networking & Security
`SigmaOS-firewall` _(canonical)_, `SigmaOS-network`, `SigmaOS-networking`, `SigmaOS-network-discovery`, `SigmaOS-domain-blocker`, `SigmaOS-vpn-pia`, `SigmaOS-secure-boot`, `SigmaOS-crypto`, `SigmaOS-auth`, `SigmaOS-audit`, `SigmaOS-appsec`, `SigmaOS-permissions`, `SigmaOS-package-signing`, `SigmaOS-rollback`

### Inspiration Reference Repos
Tracking upstream sources and cross-distro inspiration:
`SigmaOS-linuxmint`, `SigmaOS-arch`, `SigmaOS-archlinux-*` (bootstrap, branding, build, config, ci, etc.), `SigmaOS-compatibility`, `SigmaOS-distro`, `SigmaOS-extended-distro`

---

## Repo Governance Rules

Every active repository **must** have:

1. `COMPONENT.toml` — tier, subsystem, maturity, license, exported interfaces, dependencies
2. Compile-clean `cargo check --lib` with zero warnings
3. At least one test module (`#[cfg(test)]`)
4. No `.md` or `.txt` files on `main` branch
5. Single `main` (or `master` for wiki) branch — no dangling remote branches

**Repo taxonomy**:

| Type | Description |
|:---|:---|
| `core` | Canonical architectural backbone (Tier 0–5, 34 repos) |
| `compatibility` | Cross-distro or cross-platform compatibility shims |
| `interface` | Public API/ABI contracts only |
| `app` | End-user application or tooling |
| `experimental` | Active R&D, not production-ready |
| `archive` | Historical or deprecated; read-only |
