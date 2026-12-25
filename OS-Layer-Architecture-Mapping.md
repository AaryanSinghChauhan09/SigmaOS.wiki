# SigmaOS 5-Layer OS Architecture & Repository Mapping

> **Last Updated:** 2026-12-25 | **Scope:** How SigmaOS maps the 5 classic operating-system layers onto its modular repository fleet (`SigmaOS` + `SigmaOS-*`)

Unlike a monolithic single-repo hobby OS, SigmaOS separates each operating-system layer into dedicated single-responsibility repositories orchestrated by the [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) connector (`COMPONENTS.toml`, `SWAP.toml`, `scripts/sigma_hub.sh`).

---

## 1. Boot & Firmware Layer (`/boot`)

| Responsibility | SigmaOS Repositories & Artifacts |
|---|---|
| **Bootloader configs & assets** (`grub.cfg`, `limine.cfg`, splash, fonts) | `SigmaOS-grub`, `SigmaOS-grub-configurator`, `SigmaOS-systemd-boot`, `SigmaOS-bootloader-installation`, `SigmaOS-bootloader-theme`, `SigmaOS-ISO` (`iso/debian-live/`, `iso/archiso/`) |
| **UEFI Secure Boot & recovery** | `SigmaOS-ISO/scripts/sign-iso-secureboot.sh`, `shim-signed` + `grub-efi-amd64-signed`, `SigmaOS-recovery`, `SigmaOS-recovery-boot` |

---

## 2. Kernel Space (`/kernel`)

| Subsystem | SigmaOS Repositories |
|---|---|
| **Architecture-specific (`/arch`)** (`x86_64`, `aarch64`, interrupts, context switch) | `SigmaOS-kernel`, `SigmaOS-kernel-arch`, `SigmaOS-kernel-debian`, `SigmaOS-kernel-ubuntu`, `SigmaOS-kernel-fedora`, `SigmaOS-kernel-gentoo`, `SigmaOS-kernel-mint` |
| **Memory management (`/mm`)** (page frame / buddy / slab / heap allocators) | `SigmaOS-allocators`, `SigmaOS-kernel` |
| **Process & scheduling (`/sched`)** | `SigmaOS-job-control`, `SigmaOS-kernel`, `SigmaOS-linux-cachy` |
| **Virtual File System (`/vfs`) & storage** (`ext4`, `FAT32`, `tmpfs`, `btrfs`) | `SigmaOS-btrfs`, `SigmaOS-filesystem`, `SigmaOS-kernel` |
| **Device drivers (`/drivers`) & I/O** (NVMe, AHCI, HID, timers, framebuffer) | `SigmaOS-io-uring`, `SigmaOS-kernel-module`, `SigmaOS-kernel-headers`, `SigmaOS-udev` |
| **System call interface (`/syscall`)** | `SigmaOS-syscall-dispatcher`, `SigmaOS-kernel-call` |

---

## 3. System Libraries & Runtime (`/lib` / `/sysroot`)

| Responsibility | SigmaOS Repositories |
|---|---|
| **Standard library (`libc` / runtime shims)** | `SigmaOS-glibc-compat`, `SigmaOS-libudev0-shim` |
| **IPC, D-Bus & system daemons** | `SigmaOS-dbus`, `SigmaOS-power-profiles-daemon`, `SigmaOS-daemon-apt`, `SigmaOS-session-logger`, `SigmaOS-network-setup`, `SigmaOS-ethernet`, `SigmaOS-qos`, `SigmaOS-load-balancer` |

---

## 4. Userland & Applications (`/user` / `/bin`)

| Subsystem | SigmaOS Repositories |
|---|---|
| **Init system (`/sbin/init`, PID 1)** | `SigmaOS-inittab`, `SigmaOS-init`, `SigmaOS-init-systemd`, `SigmaOS-init-openrc`, `SigmaOS-init-runit`, `SigmaOS-systemd*` |
| **Core utilities (`/bin`, `/usr/bin`)** | `SigmaOS-binutils`, `SigmaOS-cut`, `SigmaOS-expand`, `SigmaOS-fmt`, `SigmaOS-groups`, `SigmaOS-pinky`, `SigmaOS-printf`, `SigmaOS-seq`, `SigmaOS-stdbuf`, `SigmaOS-unexpand`, `SigmaOS-who`, `SigmaOS-cli-router` |
| **Package manager & repo overlays** | `SigmaOS-packages`, `SigmaOS-apt-cache`, `SigmaOS-dpkg*`, `SigmaOS-apt*`, `SigmaOS-pacman-alternatives`, `SigmaOS-pkgs`, `SigmaOS-pkgs-deb`, `SigmaOS-sbuild`, `SigmaOS-piuparts`, `SigmaOS-autopkgtest`, `SigmaOS-unattended-upgrades` |
| **Security & firewall** | `SigmaOS-apparmor`, `SigmaOS-ufw`, `SigmaOS-firewall`, `SigmaOS-sec-audit`, `SigmaOS-auditd` |
| **Display server, compositor & UI** | `SigmaOS-desktop`, `SigmaOS-hyprland`, `SigmaOS-waybar-themes`, `SigmaOS-cinnamon*`, `SigmaOS-media-player`, `SigmaOS-image-viewer`, `SigmaOS-graphing-calculator`, `SigmaOS-office-web` |

---

## 5. Build System, Tooling & Assets (`/build`, `/scripts`, `/docs`)

| Layer Artifact | Monolithic Layout Equivalent | SigmaOS Equivalent |
|---|---|---|
| **Build orchestration** | `Makefile`, workspace `Cargo.toml` | [SigmaOS/Makefile](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/main/Makefile), `SigmaOS/Cargo.toml`, `scripts/sigma_hub.sh`, `SWAP.toml` |
| **Toolchain & target specs** | `linker.ld`, custom `.json` targets | `SigmaOS-kernel` linker scripts / target specs, `SigmaOS-sbuild`, `SigmaOS-binutils` |
| **Image & ISO generation** | `scripts/` (`xorriso`, `dd`, `mkfs`) | `SigmaOS-ISO/scripts/build_archiso.sh`, `build_debian_live.sh`, `live-usb-builder` |
| **Emulation & CI testing** | `/tests` + QEMU runners | `SigmaOS-ISO/scripts/ci/qemu_*.sh` (`boot-smoke`, `installer-e2e`, `debian-installer-e2e`, `secureboot-e2e`), per-repo `tests/` + `SigmaOS-autopkgtest` + `SigmaOS-piuparts` |
| **Rootfs overlay & configs** | `/rootfs`, `/etc` | `SigmaOS-ISO/iso/archiso/airootfs/`, `SigmaOS-ISO/iso/debian-live/config/includes.chroot/`, `SigmaOS-declarative-operating-system-configuration` |
| **Architecture & component docs** | `/docs` | [SigmaOS.wiki](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki), per-repo `wiki/Home.md`, `STATUS.md`, `AI-AGENT-STATUS.md`, and `.agents/skills/*/SKILL.md` |
