# Architecture

This document specifies the canonical architectural design of SigmaOS: its tiered structure, contract boundaries, component responsibilities, inter-process communication models, and boot execution flow.

---

## Architectural Principles & Design Tenets

SigmaOS is designed as a principled, maintainable, modular operating system and Linux distribution platform. Six foundational architectural tenets govern every system boundary:

1. **Minimal Kernel Philosophy (Microkernel-inspired)**  
   The kernel executes in privileged supervisor mode and restricts itself to irreducible primitives: physical frame management, virtual memory paging, CPU scheduling, interrupt dispatching, and capability grants. Device drivers, filesystems, networking stacks, and user-facing daemons run in isolated user space.

2. **Strict Layered Dependency DAG**  
   The platform is partitioned into six tiers (Tier 0 through Tier 5). Dependencies flow strictly downward. Tier $N$ may consume APIs from Tier $\le N-1$; no circular dependencies, horizontal spaghetti coupling, or upward abstractions are permitted.

3. **Separation of Mechanism and Policy**  
   Low-level components provide raw mechanisms (e.g., how to preempt a thread, how to deliver a packet, how to write a disk block); high-level components declare and enforce policies (e.g., CFS/BORE fairness weights, firewall rule sets, storage allocation quotas).

4. **Component Contracts (`COMPONENT.toml`)**  
   Every repository contains a declarative `COMPONENT.toml` contract defining its tier, maturity level, exported interfaces, IPC protocols, and required runtime dependencies.

5. **Defensive Programming & Fail-Fast Boundaries**  
   Public APIs accept validated inputs, validate preconditions before execution, return strongly typed `Result<T, E>` types without silent error suppression, and fail deterministically on invariants.

6. **Deterministic Testability**  
   All tiers provide self-contained unit and integration test suites using Arrange-Act-Assert (AAA) conventions, enabling hermetic continuous integration without requiring physical target hardware for basic logic verification.

---

## The 6-Tier Architecture Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ TIER 5: DESKTOP SHELL & CURATED ECOSYSTEM                                   │
│  - SigmaOS-display-manager  : Wayland greeter & user authentication         │
│  - SigmaOS-session-manager  : User session lifecycle, XDG autostart        │
│  - SigmaOS-desktop          : Core desktop umbrella & compositor glue      │
│  - SigmaOS-window-manager   : Tiling / floating Wayland window management   │
│  - SigmaOS-panel            : Status bar, system tray & indicators          │
│  - SigmaOS-launcher         : Keyboard-driven application launcher & runner │
│  - SigmaOS-settings         : Centralized system configuration GUI / daemon │
│  - SigmaOS-theme            : Elementary/Omarchy CSS & color theming        │
│  - SigmaOS-notification     : Freedesktop notification server daemon        │
│  - SigmaOS-app-center       : Curated software store & Flatpak/APT frontend │
│  - SigmaOS-apps             : Essential curated applications suite          │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 4: DISTRIBUTION & DEPLOYMENT                                           │
│  - SigmaOS-installer        : Guided disk partitioning & OS install engine  │
│  - SigmaOS-live-iso         : Bootable hybrid ISO generator & squashfs init │
│  - SigmaOS-first-boot       : Post-install onboarding wizard & user setup   │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 3: PACKAGE SYSTEM & RUNTIME                                            │
│  - SigmaOS-packages         : High-level package manager CLI & repo sync    │
│  - SigmaOS-package-manager  : Unified transaction engine & lock manager     │
│  - SigmaOS-apt              : Debian/Ubuntu APT repository integration      │
│  - SigmaOS-dpkg             : Low-level binary package archive extractor    │
│  - SigmaOS-update           : Atomic system update & rollback engine        │
│  - SigmaOS-keyring          : GPG/Ed25519 repository signature verification │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 2: SECURITY & HARDWARE SUBSYSTEMS                                      │
│  - SigmaOS-security         : Capability tokens, sandbox & privilege sep   │
│  - SigmaOS-policy           : System-wide declarative security policy rules │
│  - SigmaOS-firewall         : Packet filtering, nftables/eBPF network rules │
│  - SigmaOS-hardware         : Device discovery, udev/sysfs topology tree    │
│  - SigmaOS-drivers          : Modular plug-in driver interface & abstraction│
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 1: BOOT, INIT & SYSTEM RUNTIME                                         │
│  - SigmaOS-boot             : EFI stub, multiboot2 loader & early handover  │
│  - SigmaOS-init             : PID 1 init process & early runtime setup      │
│  - SigmaOS-service-manager  : Dependency DAG service supervisor & sockets   │
│  - SigmaOS-system           : System state coordinator, runlevels & power   │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼──────────────────────────────────────┐
│ TIER 0: KERNEL & CORE RUNTIME                                               │
│  - SigmaOS-kernel           : Microkernel core (scheduler, VMM, syscalls)   │
│  - SigmaOS-core             : Core data structures, primitives, byte alloc  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Detailed Tier Breakdown

### Tier 0 — Kernel & Core Runtime

Tier 0 represents the foundational execution platform. It is strictly autonomous, requiring no dependencies on upper tiers.

#### 1. `SigmaOS-kernel`
- **CPU Scheduling**: Preemptive priority scheduler supporting pluggable scheduling algorithms (e.g., EEVDF, BORE, and real-time round-robin). Provides context switching, thread control blocks (TCBs), and hardware timer interrupts.
- **Virtual Memory Management (VMM)**: Page table manipulation (4-level x86_64 / AArch64 page tables), virtual memory mappings, kernel higher-half mappings, page fault handling, and copy-on-write (COW).
- **Physical Memory Management (PMM)**: Buddy allocator and bitmap frame allocators tracking physical RAM pages.
- **Syscall Dispatcher**: High-performance architecture-specific entry points (`syscall`/`sysret`) validating user pointer boundaries and invoking capability-checked handlers.
- **Capability Tokens**: Lightweight object-capability system inspired by Capsicum and seL4 for secure resource handles.

#### 2. `SigmaOS-core`
- **Fundamental Primitives**: `no_std`-compatible core structures, lockless ring buffers, fixed-capacity arrays, bounded strings, and bitwise utilities.
- **Error Abstractions**: Unified `KernelResult<T>` and `CoreError` models.
- **Memory Buffer Slices**: Zero-copy byte slices and DMA-safe memory descriptors.

---

### Tier 1 — Boot, Init & System Runtime

Tier 1 brings the operating system from firmware handover to a fully supervised multi-user service state.

#### 1. `SigmaOS-boot`
- **Bootloader Integration**: UEFI PE/COFF stubs, Multiboot2 headers, and Limine protocol compliance.
- **Early Hardware Handover**: Framebuffer discovery, ACPI RSDP/XSDT table parsing, SMP core spin-up, and device tree enumeration.
- **Initramfs Loading**: Unpacking early ramdisk archives into memory for rootfs mounting.

#### 2. `SigmaOS-init`
- **PID 1 Execution**: The root user process responsible for adopting orphaned processes, reaping zombie tasks, and launching the service supervisor.
- **Mount Orchestration**: Mounting `/proc`, `/sys`, `/dev`, `/run`, and remounting the root filesystem read-only or read-write.
- **Early Logging**: Setting up early kernel ring buffer logs (`klog`) and console tty allocation.

#### 3. `SigmaOS-service-manager`
- **Service Dependency Graph**: Directed Acyclic Graph (DAG) for service startup order with automatic parallel service activation.
- **Socket Activation**: Pre-opening TCP/UNIX sockets to allow instantaneous daemon activation on first connection.
- **Health Monitoring & Auto-Restart**: Watchdog timers, cgroup resource limits, and restart throttling.

#### 4. `SigmaOS-system`
- **Runlevel & Target Management**: Transitioning between `rescue.target`, `multi-user.target`, and `graphical.target`.
- **System Power Operations**: Clean shutdown, reboot, suspend-to-RAM, and ACPI power-off sequencing.
- **Host & Time Synchronization**: Local clock, RTC management, and machine identification.

---

### Tier 2 — Security & Hardware Subsystems

Tier 2 isolates hardware interaction and enforces system-wide security policies.

#### 1. `SigmaOS-security`
- **Process Sandboxing**: Namespace isolation (PID, mount, network, IPC, UTS) and Landlock/seccomp filter synthesis.
- **Capability Management**: Granular token validation (e.g., `CAP_NET_BIND`, `CAP_SYS_ADMIN`, `CAP_DEVICE_READ`).
- **Privilege Separation**: Dropping privileges post-initialization for background daemons.

#### 2. `SigmaOS-policy`
- **Declarative Policy Engine**: Rule-based access control engine verifying resource requests against defined security profiles.
- **Role-Based Access Control (RBAC)**: Distinguishing between standard users, system daemons, operators, and administrative processes.

#### 3. `SigmaOS-firewall`
- **Packet Filtering**: In-kernel and user-space packet evaluation using nftables / eBPF abstractions.
- **Default-Deny Policy**: Secure-by-default inbound network filtering with dynamic connection tracking (conntrack).
- **Zone-Based Rules**: Home, Work, Public, and Air-Gapped security zones.

#### 4. `SigmaOS-hardware`
- **Device Topology Tree**: Sysfs/udev event parsing and persistent device naming (`/dev/disk/by-id/`, `/dev/input/by-path/`).
- **Power Management**: Device idle states, CPU frequency governors, and thermal zone monitoring.

#### 5. `SigmaOS-drivers`
- **Modular Driver Model**: Pluggable driver interfaces defining clear traits (`BlockDevice`, `CharDevice`, `NetworkInterface`, `DisplayController`, `InputDevice`).
- **User-Space Driver Isolation**: Faulty drivers crash independently without causing kernel panics.

---

### Tier 3 — Package System & Base Runtime

Tier 3 provides robust package management, repository synchronization, and atomic system updates based on the Debian/Ubuntu ecosystem while integrating modern immutability concepts.

#### 1. `SigmaOS-packages`
- **Package Management CLI**: User-facing utility (`sigma-pkg`) with clear verbs: `install`, `remove`, `update`, `search`, `info`, and `verify`.
- **Dependency Solver**: Fast SAT-based dependency resolution algorithm resolving complex version constraints.

#### 2. `SigmaOS-package-manager`
- **Transaction Engine**: ACID-compliant package transactions (all changes succeed or cleanly roll back).
- **Global Lock Coordinator**: Preventing concurrent database corruption via advisory file locks and DBus status notifications.

#### 3. `SigmaOS-apt`
- **Debian/Ubuntu Compatibility**: Parsing `sources.list`, downloading Release/InRelease indexes, and resolving `.deb` package repositories.
- **Mirror Failover**: Automatic latency measurement and healthy mirror selection.

#### 4. `SigmaOS-dpkg`
- **Debian Archive Engine**: Low-level reading and writing of `ar` archives, `control.tar.gz/xz`, and `data.tar.gz/xz/zstd`.
- **Maintainer Scripts**: Sandboxed execution of `preinst`, `postinst`, `prerm`, and `postrm` scriptlets.

#### 5. `SigmaOS-update`
- **Atomic System Updates**: A/B root filesystem updates or btrfs/zfs subvolume snapshot integration.
- **Rollback Protection**: Automated health-check verification during boot; triggers automatic rollback if the new system fails to initialize within 60 seconds.

#### 6. `SigmaOS-keyring`
- **Cryptographic Trust Anchor**: Storage and verification of GPG and Ed25519 signing keys.
- **Signature Verification**: Validating package and repository checksums before any archive extraction occurs.

---

### Tier 4 — Distribution & Deployment

Tier 4 delivers the complete operating system to user hardware.

#### 1. `SigmaOS-installer`
- **Disk Partitioning Engine**: GPT partitioning, EFI System Partition (ESP) formatting, LUKS encryption setup, and LVM/Btrfs subvolume layout.
- **System Extraction**: Transferring base system images with progress reporting and localized configuration.
- **Bootloader Configuration**: Installing GRUB/systemd-boot entries and generating `/etc/fstab`.

#### 2. `SigmaOS-live-iso`
- **Hybrid ISO Generator**: Creating bootable dual UEFI/BIOS ISO-9660 images with El Torito headers.
- **OverlayFS Live Environment**: Combining read-only compressed SquashFS system images with a tmpfs writable memory layer.

#### 3. `SigmaOS-first-boot`
- **Onboarding Wizard**: Initial post-install setup: hostname selection, time zone selection, primary user creation with sudo grants, keyboard layout test, and network setup.
- **Hardware Profile Adaptation**: Detecting virtual machines (QEMU, VirtualBox, VMware) or physical GPU vendors (AMD, Intel, Nvidia) to configure appropriate acceleration drivers.

---

### Tier 5 — Desktop Shell & Curated Ecosystem

Tier 5 delivers the user-facing graphical environment, prioritizing clean elementary design, distraction-free typography, and responsive Wayland compositing.

#### 1. `SigmaOS-display-manager`
- **Wayland Login Greeter**: Crisp graphical login screen supporting multi-user selection, PAM authentication, session type selection, and accessibility scaling.

#### 2. `SigmaOS-session-manager`
- **XDG Session Coordinator**: Launching environment variables (`WAYLAND_DISPLAY`, `XDG_CURRENT_DESKTOP=SigmaOS`), executing `/etc/xdg/autostart` desktop files, and coordinating session lock/logout/shutdown.

#### 3. `SigmaOS-desktop`
- **Desktop Coordinator**: Top-level glue binding window manager, panels, background wallpaper rendering, and desktop hotkeys into a cohesive experience.

#### 4. `SigmaOS-window-manager`
- **Wayland Window Management**: Fluid tiling and floating window layout algorithms, interactive workspace switching, window rules, and multi-monitor layout management.

#### 5. `SigmaOS-panel`
- **Top / Bottom Panel Bar**: Applet bar displaying application launcher button, active window titles, system tray (StatusNotifierItem), clock/calendar, battery, volume, and network status.

#### 6. `SigmaOS-launcher`
- **Application Search & Runner**: Keyboard-triggered modal launcher (`Super + Space`) indexing `.desktop` files, calculating fuzzy matches, running commands, and performing quick calculations.

#### 7. `SigmaOS-settings`
- **Unified Control Panel**: Native settings hub managing Displays, Wi-Fi/Ethernet, Bluetooth, Sound, Power profiles, Default Apps, Users, and System Information.

#### 8. `SigmaOS-theme`
- **Visual Design System**: Curated color palettes (Light, Dark, High-Contrast), GTK/Qt style tokens, elementary-inspired rounded corners, consistent icon sets, and monospace/sans-serif typography configurations.

#### 9. `SigmaOS-notification`
- **Notification Daemon**: Implementation of the `org.freedesktop.Notifications` D-Bus specification with toast banners, actions, notification sound triggers, and a unified notification center history.

#### 10. `SigmaOS-app-center`
- **Software Store**: Polished application discovery GUI highlighting curated native apps, Flatpaks, and verified Debian packages with screenshots, ratings, and one-click installation.

#### 11. `SigmaOS-apps`
- **Curated Default Applications**: High-quality essential utilities adhering strictly to human interface guidelines (Terminal, Text Editor, File Manager, Calculator, Image Viewer, Media Player).

---

## Component Contract Specification (`COMPONENT.toml`)

Every canonical repository in the SigmaOS ecosystem contains a root-level `COMPONENT.toml`. This declarative manifest enforces contract boundaries and enables automated toolchains to audit the DAG:

```toml
[component]
name = "SigmaOS-session-manager"
tier = 5
subsystem = "desktop"
maturity = "alpha"
version = "0.1.0"
license = "MIT"

[interfaces]
exported_crates = ["sigmaos_session_manager"]
ipc_protocols = ["org.freedesktop.login1", "org.sigmaos.SessionManager"]

[dependencies]
required_tiers = [0, 1, 2]
internal_components = [
    "SigmaOS-system",
    "SigmaOS-security"
]

[testing]
unit_tests = true
integration_tests = true
deterministic = true
```

---

## Inter-Process Communication & Interface Boundaries

1. **Syscall Boundary (Kernel $\leftrightarrow$ Userspace)**  
   The boundary between Tier 0 and Tier 1+ is enforced by hardware privilege separation (Ring 0 $\leftrightarrow$ Ring 3). Syscalls pass capability descriptors; memory pointers are strictly checked for user space bounds before dereference.

2. **D-Bus & Varlink IPC (Daemons $\leftrightarrow$ Desktop Shell)**  
   System daemons expose standard FreeDesktop and custom SigmaOS IPC interfaces over UNIX domain sockets (`/run/dbus/system_bus_socket`). Methods are strongly typed and authenticated via Unix peer credentials (`SO_PEERCRED`).

3. **Wayland Protocol (Compositor $\leftrightarrow$ Clients)**  
   Graphical windows communicate with the Wayland display manager and window manager using standard Wayland protocols (`wl_compositor`, `xdg_shell`, `wlr-layer-shell`).

---

## Boot Execution Flow: From Firmware to Desktop

```mermaid
sequenceDiagram
    autonumber
    participant FW as Firmware (UEFI/BIOS)
    participant Boot as SigmaOS-boot
    participant Kernel as SigmaOS-kernel
    participant Init as SigmaOS-init (PID 1)
    participant SM as SigmaOS-service-manager
    participant DM as SigmaOS-display-manager
    participant Shell as SigmaOS-desktop / Shell

    FW->>Boot: Handover execution to EFI stub
    Boot->>Boot: Enumerate ACPI, RAM & framebuffer
    Boot->>Kernel: Jump to kernel entry with boot info
    Kernel->>Kernel: Init PMM, VMM, Scheduler & Interrupts
    Kernel->>Init: Spawn PID 1 in user space
    Init->>Init: Mount /proc, /sys, /dev
    Init->>SM: Exec service supervisor
    SM->>SM: Resolve service DAG & start udev/network/dbus
    SM->>DM: Start display manager
    DM->>DM: Display login greeter
    DM->>Shell: Authenticate user & launch desktop session
    Shell->>Shell: Initialize panel, launcher & WM
```
