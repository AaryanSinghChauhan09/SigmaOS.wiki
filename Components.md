# Components Registry

This document serves as the canonical registry for the **Canonical Repositories** in the SigmaOS operating system platform.

The system is structured in a strict **6-Tier Architecture** (see [Architecture](Architecture.md)). Every active repository belongs to exactly one tier, adheres to a declarative `COMPONENT.toml` contract, and depends strictly on lower tiers.

> **Status Legend**:
> - **Alpha**: Repository fully scaffolded, typed `COMPONENT.toml` contract validated, zero compiler warnings/errors under `cargo check`, comprehensive unit test suites passing deterministically.
> - **Beta**: Integrated across tiers, IPC/socket activation operational, automated end-to-end integration tests active.
> - **Stable**: Shipped on production live ISO releases, ABI freeze, long-term support (LTS).

---

## Umbrella & Foundation Repositories

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) | Main canonical umbrella repository linking the complete 6-tier architecture, system synthesis, and 1,600+ classified components. | Alpha | MIT | `sigmaos` (core, distro, media, runtime, system, virt) | Verified (`cargo check --lib`) |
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
| [SigmaOS-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-boot) | EFI stub loader, Multiboot2 headers, ACPI table enumeration, and early initramfs unpacking. | Alpha | MIT | `sigmaos_boot` (efi, multiboot, acpi) | Passing (6/6) |
| [SigmaOS-init](https://github.com/AaryanSinghChauhan09/SigmaOS-init) | Root PID 1 process: adopts orphaned processes, reaps zombies, mounts pseudo-filesystems (`/proc`, `/sys`). | Alpha | MIT | `sigmaos_init` (pid1, mount, signal) | Passing (6/6) |
| [SigmaOS-service-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-service-manager) | Dependency DAG service supervisor, socket activation, health watchdog, and auto-restart engine. | Alpha | MIT | `sigmaos_service_manager` (supervisor, dag, socket) | Passing (6/6) |
| [SigmaOS-system](https://github.com/AaryanSinghChauhan09/SigmaOS-system) | System target / runlevel coordinator, ACPI power state sequencing, RTC and machine-id configuration. | Alpha | MIT | `sigmaos_system` (targets, power, state) | Passing (10/10) |

---

## Tier 2 — Security & Hardware Subsystems (5)

Process sandboxing, access control policy, packet filtering, and modular driver interfaces.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-security](https://github.com/AaryanSinghChauhan09/SigmaOS-security) | Process sandboxing, Linux namespace wrappers, Landlock/seccomp filters, and capability tokens. | Alpha | MIT | `sigmaos_security` (sandbox, caps, seccomp) | Passing (8/8) |
| [SigmaOS-policy](https://github.com/AaryanSinghChauhan09/SigmaOS-policy) | Declarative access control rules, role-based security profiles (RBAC), and privilege verification. | Alpha | MIT | `sigmaos_policy` (engine, rbac, rules) | Passing (7/7) |
| [SigmaOS-firewall](https://github.com/AaryanSinghChauhan09/SigmaOS-firewall) | Packet filter engine, nftables/eBPF abstraction, default-deny stateful connection tracking. | Alpha | MIT | `sigmaos_firewall` (filter, conntrack, rules) | Passing (7/7) |
| [SigmaOS-hardware](https://github.com/AaryanSinghChauhan09/SigmaOS-hardware) | Sysfs/udev device topology discovery, CPU frequency governors, and thermal zone monitoring. | Alpha | MIT | `sigmaos_hardware` (discovery, topology, power) | Passing (7/7) |
| [SigmaOS-drivers](https://github.com/AaryanSinghChauhan09/SigmaOS-drivers) | Modular driver trait definitions (`BlockDevice`, `NetworkInterface`, `DisplayController`, `InputDevice`). | Alpha | MIT | `sigmaos_drivers` (traits, registry, user_driver) | Passing (7/7) |

---

## Tier 3 — Package System & Base Runtime (6)

Debian/Ubuntu package compatibility, repository synchronization, and atomic system updates.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-packages](https://github.com/AaryanSinghChauhan09/SigmaOS-packages) | Unified package management CLI (`sigma-pkg`), repository cache synchronization, and query tools. | Alpha | MIT | `sigmaos_packages` (cli, cache, solver) | Passing (7/7) |
| [SigmaOS-package-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-package-manager) | ACID transaction engine, global database lock coordinator, and rollback journal. | Alpha | MIT | `sigmaos_package_manager` (transaction, lock, db) | Passing (7/7) |
| [SigmaOS-apt](https://github.com/AaryanSinghChauhan09/SigmaOS-apt) | Debian/Ubuntu APT repository index parser (`Release`, `Packages.gz`), mirror ping, and dependency solver. | Alpha | MIT | `sigmaos_apt` (repo, index, resolver) | Passing (6/6) |
| [SigmaOS-dpkg](https://github.com/AaryanSinghChauhan09/SigmaOS-dpkg) | Low-level `.deb` binary archive extractor (`ar`, `tar.gz/xz/zstd`), control metadata, and scriptlet runner. | Alpha | MIT | `sigmaos_dpkg` (archive, control, scriptlet) | Passing (7/7) |
| [SigmaOS-update](https://github.com/AaryanSinghChauhan09/SigmaOS-update) | Atomic A/B root filesystem update engine, Btrfs snapshot triggers, and automatic boot rollback. | Alpha | MIT | `sigmaos_update` (ab_update, snapshot, rollback) | Passing (6/6) |
| [SigmaOS-keyring](https://github.com/AaryanSinghChauhan09/SigmaOS-keyring) | Cryptographic trust anchor: GPG and Ed25519 repository and package signature verification. | Alpha | MIT | `sigmaos_keyring` (gpg, ed25519, verify) | Passing (7/7) |

---

## Tier 4 — Distribution & Deployment (3)

Live media creation, guided system installation, and post-installation user onboarding.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-installer) | Guided Calamares-style installation engine: GPT partitioning, LUKS encryption, filesystem formatting. | Alpha | MIT | `sigmaos_installer` (partition, format, deploy) | Passing (6/6) |
| [SigmaOS-live-iso](https://github.com/AaryanSinghChauhan09/SigmaOS-live-iso) | Dual UEFI/BIOS bootable hybrid ISO generator, SquashFS compression, and OverlayFS live root. | Alpha | MIT | `sigmaos_live_iso` (iso_builder, squashfs, overlay) | Passing (6/6) |
| [SigmaOS-first-boot](https://github.com/AaryanSinghChauhan09/SigmaOS-first-boot) | Initial user setup wizard: user account creation, sudo configuration, timezone, keyboard, hardware profiles. | Alpha | MIT | `sigmaos_first_boot` (wizard, user, config) | Passing (7/7) |

---

## Tier 5 — Desktop Shell & Curated Ecosystem (11)

Elementary and Omarchy-inspired Wayland desktop shell, theming, notifications, settings, and curated application suite.

| Repository | Description | Maturity | License | Key Crates / Modules | Tests |
|:---|:---|:---:|:---:|:---|:---:|
| [SigmaOS-display-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-display-manager) | Wayland login greeter, user authentication via PAM, session startup, and display configuration. | Alpha | MIT | `sigmaos_display_manager` (greeter, pam, session) | Passing (6/6) |
| [SigmaOS-session-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-session-manager) | XDG session lifecycle coordinator, autostart runner, screensaver / screen lock coordinator. | Alpha | MIT | `sigmaos_session_manager` (lifecycle, autostart) | Passing (6/6) |
| [SigmaOS-desktop](https://github.com/AaryanSinghChauhan09/SigmaOS-desktop) | Core desktop environment coordinator binding compositor, wallpaper, hotkeys, and applets. | Alpha | MIT | `sigmaos_desktop` (coordinator, hotkeys, shell) | Passing (6/6) |
| [SigmaOS-window-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-window-manager) | Wayland tiling and floating window manager, workspace animation, window rules, and monitor layout. | Alpha | MIT | `sigmaos_window_manager` (tiling, floating, layout) | Passing (6/6) |
| [SigmaOS-panel](https://github.com/AaryanSinghChauhan09/SigmaOS-panel) | Desktop applet panel bar: application launcher button, window task list, system tray, and status indicators. | Alpha | MIT | `sigmaos_panel` (panel, applets, tray) | Passing (6/6) |
| [SigmaOS-launcher](https://github.com/AaryanSinghChauhan09/SigmaOS-launcher) | Keyboard-driven application launcher and runner (`Super + Space`), fuzzy XDG `.desktop` matcher. | Alpha | MIT | `sigmaos_launcher` (fuzzy, runner, index) | Passing (6/6) |
| [SigmaOS-settings](https://github.com/AaryanSinghChauhan09/SigmaOS-settings) | Centralized control center GUI and daemon managing Displays, Audio, Wi-Fi, Users, and Bluetooth. | Alpha | MIT | `sigmaos_settings` (panel_registry, daemon) | Passing (6/6) |
| [SigmaOS-theme](https://github.com/AaryanSinghChauhan09/SigmaOS-theme) | Curated visual design system: elementary/Omarchy styles, light/dark color tokens, GTK/Qt themes, icons. | Alpha | MIT | `sigmaos_theme` (palette, tokens, gtk_theme) | Passing (6/6) |
| [SigmaOS-notification](https://github.com/AaryanSinghChauhan09/SigmaOS-notification) | FreeDesktop `org.freedesktop.Notifications` daemon with animated toast banners and notification center. | Alpha | MIT | `sigmaos_notification` (daemon, dbus, toast) | Passing (6/6) |
| [SigmaOS-app-center](https://github.com/AaryanSinghChauhan09/SigmaOS-app-center) | Curated graphical software center supporting native packages, Flatpaks, and APT repositories. | Alpha | MIT | `sigmaos_app_center` (store, catalog, flatpak) | Passing (6/6) |
| [SigmaOS-apps](https://github.com/AaryanSinghChauhan09/SigmaOS-apps) | Curated essential application bundle: Terminal, File Manager, Text Editor, Calculator, Media Viewer. | Alpha | MIT | `sigmaos_apps` (terminal, editor, files, calc) | Passing (6/6) |
