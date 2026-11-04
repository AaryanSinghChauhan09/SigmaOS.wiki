# SigmaOS Master Plan: Architecture & Ecosystem Alignment Inspired by Arch Linux & Arch-Based Distributions

> [!IMPORTANT]
> This master plan defines the strategic blueprint for the entire SigmaOS multi-repository ecosystem under [github.com/AaryanSinghChauhan09](https://github.com/AaryanSinghChauhan09?tab=repositories), synthesized directly from the architectural excellence of **Arch Linux**, **CachyOS**, **EndeavourOS**, **Omarchy Linux**, **Garuda Linux**, and **Manjaro**.

---

## I. Foundational Principles: The Arch & Distro Spectrum

SigmaOS absorbs the proven engineering strengths of the Arch Linux ecosystem:

```mermaid
flowchart TD
    subgraph UpstreamInspiration["Arch Linux & Arch-Based Distro Inspirations"]
        Arch["Arch Linux<br/>(Simplicity · Rolling Release · Pacman/ALPM · AUR)"]
        Cachy["CachyOS<br/>(x86-64-v3/v4 Binaries · EEVDF/BORE Schedulers · Btrfs ZSTD · eBPF)"]
        Endeavour["EndeavourOS<br/>(Minimal Terminal Base · Friendly Installer · Rankmirrors)"]
        Omarchy["Omarchy Linux<br/>(Sovereign Wayland Desktop · QuickShell HUD · OWE Wallpaper · TTFX)"]
        Garuda["Garuda Linux<br/>(Transactional Btrfs · Snapper Hooks · Auto-CPUFreq · Zen Kernel)"]
        Manjaro["Manjaro<br/>(Hardware Detection chwd/mhwd · Staged Release Channels)"]
    end

    subgraph SigmaOSCore["SigmaOS Sovereign Architecture"]
        Kernel["SigmaOS-kernel<br/>(x86-64-v3 · EEVDF Sched · Dual-Tier zRAM)"]
        Pkg["SigmaOS-packages<br/>(SigPkg · ALPM Compatibility · Signed Repos)"]
        DE["SigmaOS-desktop-session<br/>(Hyprland Wayland · QuickShell · Zenith Shell)"]
        Snapshot["SigmaOS-timeshift<br/>(Btrfs/Snapper Hooks · Atomic Rollback)"]
        ISO["SigmaOS-iso<br/>(Archiso Pipeline · QEMU Smoke Gate · Calamares)"]
    end

    Arch --> Pkg
    Cachy --> Kernel
    Endeavour --> ISO
    Omarchy --> DE
    Garuda --> Snapshot
    Manjaro --> Kernel
```

### The 5 Architectural Pillars Adapted from Arch Distros

1. **Simplicity & The Arch Way (K.I.S.S. & Pristine Sources)**
   - No unnecessary abstraction layers or obfuscated configuration scripts.
   - Configuration is declarative, human-readable, and versioned in [SigmaOS-config](https://github.com/AaryanSinghChauhan09/SigmaOS-config).
2. **CachyOS Performance Philosophy (High-Performance Hardware Specialization)**
   - Minimum CPU baseline: **x86-64-v3** (AVX2, FMA, BMI1/BMI2) with runtime detection for **x86-64-v4** (AVX-512).
   - EEVDF (Earliest Eligible Virtual Deadline First) and BORE (Burst-Oriented Response Enhancer) scheduling algorithms for sub-millisecond interactive latency.
   - Dual-tier zRAM: Fast LZ4 for active swap compression, adaptive ZSTD for cold page pools.
3. **Omarchy & EndeavourOS User Experience (Minimalist Terminal + Sovereign Wayland)**
   - Ultra-fast terminal-first workstation booting into a Wayland compositor (Hyprland / Zenith DE).
   - QuickShell HUD (`SigmaOS-quickshell`) for system monitoring, status bars, and app launching.
4. **Garuda & Snapper Resilience (Zero-Risk Rolling Updates)**
   - Every package transaction triggers an automatic pre-snapshot and post-snapshot hook.
   - If an update fails health checks, GRUB/Limine allows instant one-click boot into the read-only prior snapshot with full `/home` preservation.
5. **Manjaro Staged Release Channels**
   - Three-tier channel promotion: `Edge` (instant upstream builds) -> `Testing` (1-week stabilization) -> `Stable` (verified release).

---

## II. Mapping Existing GitHub Repositories to Arch Subsystems

Audit of the active repositories under [github.com/AaryanSinghChauhan09](https://github.com/AaryanSinghChauhan09?tab=repositories):

| Architectural Tier | Canonical Repository on GitHub | Arch / Distro Upstream Inspiration | Role & Responsibility |
| :--- | :--- | :--- | :--- |
| **Meta Integration** | `SigmaOS` | Arch Linux meta / base | System integration manifest, CI smoke tests, submodule pinning |
| **Base System** | `Sigma` | `omacom/omarchy`, `mintsystem` | Essential CLI tools, system report, base runtime |
| **Kernel Core** | `SigmaOS-kernel` | `linux-aurora`, CachyOS Zen Kernel | Microkernel core, x86-64-v3 EEVDF scheduler, page allocators |
| **Core Abstractions** | `SigmaOS-core` | Arch Linux `filesystem` & `glibc` | Syscall boundary, init bootstrap, process lifecycle |
| **Package Kit** | `SigmaOS-packages-kit` | `pacman`, `libalpm` | C/Rust library for transactional package operations |
| **Package Tools** | `SigmaOS-packages-tools` | `makepkg`, `yay`, `paru` | PKGBUILD compiler, chroot builder, dependency solver |
| **Mirror Management** | `SigmaOS-mirror` | `reflector`, `eos-rankmirrors` | Geo-latency probing, parallel speed testing, mirrorlist generation |
| **Hardware Detection** | `SigmaOS-drivers` | Manjaro `mhwd`, CachyOS `chwd` | PCI/USB hardware scanning, proprietary driver orchestration |
| **Storage & NVMe** | `SigmaOS-nvme` | Arch NVMe-CLI & VirtIO-blk | High-throughput direct block I/O, trim, SMART monitoring |
| **Wireless & Net** | `SigmaOS-wifi` | `iwd`, `wpa_supplicant` | Fast roaming Wi-Fi daemon, interface provisioning |
| **Network Core** | `SigmaOS-network` | `systemd-networkd`, `iproute2` | TCP/IP stack, BPF/XDP packet filter, namespace routing |
| **Security Subsystem**| `SigmaOS-security` | Arch Security Team, AppArmor | Landlock, pledge/unveil, capability gating, LSM |
| **Compositor Session**| `SigmaOS-desktop-session`| Omarchy Hyprland & UWSM | Wayland compositor session lifecycle, XDG portal integration |
| **Desktop Shell** | `SigmaOS-quickshell` | Omarchy QuickShell | QML-based status bar, notification center, command launcher |
| **User Dotfiles** | `SigmaOS-dots-configuration`| `omadots`, Arch dotfiles | Declarative configs for Foot, Ghostty, Hyprland, Waybar |
| **System Services** | `SigmaOS-services` | Arch `systemd` units | Core daemons (dbus, udev, network, audio, power) |
| **Installer** | `SigmaOS-installer` | `calamares`, `archinstall` | Automated & guided disk partitioner, Btrfs subvolume layout |
| **ISO Builder** | `SigmaOS-iso` | `archiso` | Bootable hybrid ISO generator (GRUB2 / Limine UEFI) |
| **System Recovery** | `SigmaOS-timeshift` | Garuda `snapper-support` | Btrfs pre/post transaction snapshots, GRUB snapshot integration |
| **System Config** | `SigmaOS-config` | `/etc/` Arch defaults | Global sysctl tuning, security limits, environment variables |
| **Documentation** | `SigmaOS-docs` | ArchWiki | Canonical guides, manual pages, architectural documentation |

---

## III. Multi-Repository Deduplication & Anti-Fragmentation Plan

To honor **`AVOID FRAGMENTATION`**, **`NORMALISATION`**, and **`SINGLE RESPONSIBILITY`**:

```mermaid
graph LR
    subgraph Fragmented[Fragmented / Duplicate Repositories]
        A1[SigmaOS-github-actions]
        A2[SigmaOS-Github-Action]
        A3[SigmaOS-github-action]
        B1[SigmaOS-ISO]
        B2[SigmaOS-iso]
        B3[SigmaOS-archiso]
        C1[SigmaOS-drivers]
        C2[SigmaOS-driver]
    end

    subgraph Canonical[Canonical Single Repositories]
        TargetA[SigmaOS-github-actions]
        TargetB[SigmaOS-iso]
        TargetC[SigmaOS-drivers]
    end

    A1 --> TargetA
    A2 --> TargetA
    A3 --> TargetA
    B1 --> TargetB
    B2 --> TargetB
    B3 --> TargetB
    C1 --> TargetC
    C2 --> TargetC
```

### Action Items for Deduplication:
1. **Repository Unification**:
   - Merge `SigmaOS-github-action` into canonical `SigmaOS-github-actions`.
   - Merge `SigmaOS-ISO` into canonical `SigmaOS-iso`.
   - Merge `SigmaOS-driver` into canonical `SigmaOS-drivers`.
   - Merge `SigmaOS-software_manager` into canonical `SigmaOS-software-manager`.
2. **Canonical Manifest Pinning**:
   - Every published repository must have a single entry in [COMPONENTS.toml](file:///home/aaryansinghchauhan/SigmaOS/COMPONENTS.toml) matching its exact GitHub repository slug.
3. **No Circular Dependencies**:
   - Low-level repos (`SigmaOS-core`, `SigmaOS-kernel`) have zero dependencies on higher tiers.
   - Applications only link to public Stable C / Rust ABIs.

---

## IV. Arch-Inspired Core Subsystem Architecture

### 1. Packaging: SigPkg (`SigmaOS-packages-kit` & `SigmaOS-packages-tools`)
Modeled on `pacman` and `makepkg`:
- **Package Manifest**: Declarative specification (`.spkg` format with metadata, SHA256 checksums, and Ed25519 signature).
- **Transaction Engine**:
  1. *Prepare Phase*: Download packages, verify signatures, resolve dependency DAG.
  2. *Safety Hook*: Trigger Btrfs snapshot via `SigmaOS-timeshift`.
  3. *Commit Phase*: Atomic unpack into temporary root followed by atomic filesystem swap.
  4. *Post Hook*: Update font cache, desktop database, and rebuild initramfs if kernel updated.
- **AUR Parity**: Clean-room source-based build recipe parser allowing community-driven builds in an isolated sandbox.

### 2. Kernel & Scheduler: CachyOS Innovations (`SigmaOS-kernel`)
- **Microarchitecture Baseline**: Compile with `-C target-cpu=x86-64-v3` enabling AVX2, FMA3, and BMI2 instructions.
- **EEVDF / BORE Scheduler**: Dynamic latency sensitivity detection:
  - Interactive desktop tasks (Wayland compositor, audio server, text editor) allocated low quantum (2–5ms).
  - Background compiles and renders allocated throughput quantum (20–40ms).
- **ZRAM Dynamic Memory**:
  - Primary compressed memory pool using LZ4 for near-zero latency.
  - Secondary tiered cold pool using ZSTD for maximum memory density.

### 3. Desktop Experience: Omarchy & EndeavourOS (`SigmaOS-desktop-session` & `quickshell`)
- **Compositor**: Native Wayland shell built on Hyprland protocols and Universal Wayland Session Manager (UWSM).
- **QuickShell Interface**:
  - Unified command palette (`Super + Space`).
  - Active workspace switchers with dynamic smooth animation.
  - Built-in hardware monitor (CPU, GPU, RAM, thermals, audio levels).
- **Theming**: Dynamic palette generation extracting theme colors from desktop wallpapers (`SigmaOS-wallpaper-palette`).

### 4. System Recovery: Garuda-Style Btrfs Rollback (`SigmaOS-timeshift`)
- Subvolume layout: `@` for system root, `@home` for persistent user data, `@snapshots` for atomic checkpoints.
- Atomic rollback command:
  ```bash
  sigma-rollback --list
  sigma-rollback --restore @snapshot-2026-10-30-20-00
  ```
- Instant reboot into the known-good state with zero loss of user documents in `/home`.

---

## V. 6-Stage Bootable Vertical Slice Implementation Sequence

Every milestone requires automated proof before progressing:

```mermaid
flowchart LR
    S1["Stage 1:<br/>QEMU Boot to Shell"] --> S2["Stage 2:<br/>Ring 3 Static ELF"]
    S2 --> S3["Stage 3:<br/>VirtIO Block & FS"]
    S3 --> S4["Stage 4:<br/>VirtIO Net & Mirrors"]
    S4 --> S5["Stage 5:<br/>SigPkg Installer"]
    S5 --> S6["Stage 6:<br/>Atomic Rollback"]
```

1. **Stage 1: Boot to Serial Shell (QEMU x86_64)**
   - *Target*: `qemu-system-x86_64 -machine q35 -cpu x86-64-v3 -serial stdio`.
   - *Gate*: `make qemu-smoke` validates serial output and reaches `sigma> ` prompt.
2. **Stage 2: Run a Real Userspace Program**
   - *Target*: Isolated Ring 3 process, user page tables, `SYS_WRITE` and `SYS_EXIT` ABI.
   - *Gate*: Static ELF executable prints string and exits cleanly with code `0`.
3. **Stage 3: VirtIO Block Device & Persistent Filesystem**
   - *Target*: VirtIO-blk PCI driver, block buffer cache, Btrfs/ext2 filesystem.
   - *Gate*: Write test file, reboot QEMU, verify identical checksum on mount.
4. **Stage 4: VirtIO Network & Mirror Discovery**
   - *Target*: VirtIO-net, DHCP negotiation, UDP/ICMP echo, reflector-style mirror ranker.
   - *Gate*: Guest obtains IP, queries mirror speed test, and fetches package database.
5. **Stage 5: SigPkg Package Format & Installer**
   - *Target*: Signed `.spkg` archive, Ed25519 verification, dependency solver, atomic commit.
   - *Gate*: Install package, run binary, cleanly remove; reject unsigned or tampered packages.
6. **Stage 6: Automatic Rollback on Failed Update**
   - *Target*: Snapshot creation, watchdog health check, automatic fallback on boot panic.
   - *Gate*: Inject corrupted kernel image; watchdog triggers reboot into previous snapshot.

---

## VI. Repository Cleanliness & Maintenance Rules

To adhere to the user's explicit governance principles:
1. **Single `main` Branch Only**:
   - No stale feature branches (`feat/*`, `jules-*`) left on remotes.
   - PRs must be squash-merged and their remote branches immediately pruned.
2. **Main Branch Free of `.md` and `.txt` Files**:
   - The code branch contains strictly source code (`.rs`, `.c`, `.asm`, `.zig`, `.nim`), build scripts (`Makefile`, scripts), and declarative configs (`Cargo.toml`, `.toml`).
   - All human documentation lives exclusively in the [GitHub Wiki](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki) and on a dedicated `docs` branch.
3. **Deterministic CI Gating**:
   - Every commit to `main` must pass formatting (`cargo fmt --check`), compilation (`cargo check --lib`), standalone unit tests (`./run_sigma_tests.sh`), and the QEMU boot test (`make qemu-smoke`).

---

## VII. Immediate Action Plan

1. **Synchronize this Master Plan with the GitHub Wiki** ([Arch-Linux-Inspirations.md](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/Arch-Linux-Inspirations)).
2. **Implement the Arch Rolling Release & Pacman Engine bindings** in [SigmaOS-packages-kit](https://github.com/AaryanSinghChauhan09/SigmaOS-packages-kit).
3. **Incorporate CachyOS x86-64-v3 compiler target profiles** into `SigmaOS/Cargo.toml`.
4. **Maintain verified QEMU boot smoke tests** on every integration commit.
