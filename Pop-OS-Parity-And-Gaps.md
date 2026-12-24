# Pop!_OS Parity & Gap Analysis

> **Last Updated:** 2026-12-24 | **Scope:** SigmaOS vs. Pop!_OS (Debian/Ubuntu-based workstation & laptop engineering benchmarks)

This page tracks concrete engineering lessons and gaps between SigmaOS and **Pop!_OS**, complementing [Debian-And-Derivatives-Gap-Analysis](Debian-And-Derivatives-Gap-Analysis) and [Competitor-Parity-And-Gap-Matrix](Competitor-Parity-And-Gap-Matrix).

---

## 1. Pop!_OS Benchmark vs. SigmaOS Current State

| Pop!_OS Component / Feature | Purpose | Current SigmaOS State | Gap / Next Step for AI Agents |
|---|---|---|---|
| **COSMIC / `pop-shell`** | Rust-based Wayland compositor (`cosmic-comp`), panel/dock/launcher, and keyboard-driven auto-tiling | Hyprland/Wayland on Arch flagship (`SigmaOS-ISO`); XFCE on Debian `trixie` live ISO | `SigmaOS-cosmic`, `SigmaOS-cosmic-comp`, `SigmaOS-cosmic-panel`, `SigmaOS-pop-shell` not yet created; document tiling/Wayland parity in `SigmaOS-desktop` / `SigmaOS-hyprland` |
| **`system76-power`** | Hybrid/integrated/compute/NVIDIA GPU switching, battery/balanced/performance power profiles | `tlp` + `acpi` in `sigmaos.list.chroot`; `SigmaOS-system76-power` missing | Create `SigmaOS-system76-power` Rust daemon/CLI for GPU mode switching & power profiles (`--dry-run` safe default) |
| **`kernelstub`** | Automatic `systemd-boot` / EFI System Partition kernel & initrd entry syncing (no `grub-mkconfig` fragility) | `SigmaOS-grub`, `SigmaOS-systemd-boot` present; `SigmaOS-kernelstub` missing | Add `SigmaOS-kernelstub` (or integrate into `SigmaOS-systemd-boot`) for atomic ESP kernel/initrd + cmdline updates |
| **`popsicle`** | Multi-drive parallel USB image flasher with SHA-256 verification | `SigmaOS-mintstick` + `SigmaOS-live-usb-builder` present | Add multi-target parallel flashing & checksum verification parity |
| **`repoman`** | Clean GUI/CLI for APT/PPA/`deb822` sources and Flatpak remotes | `SigmaOS-mintsources` (`21` tests) + `SigmaOS-apt-mint` present | Unify `deb822` + Flatpak source management and wire into `SigmaOS-debian-compat` |
| **`hidpi-daemon`** | Mixed-DPI Wayland/X11 per-display scaling & fractional scaling | Static compositor config in `SigmaOS-desktop` | Add per-monitor DPI auto-detection & scaling hooks |
| **Recovery Partition (`systemd-boot` + squashfs)** | Boot-time refresh-install recovery partition preserving `/home` | `SigmaOS-recovery` (`local=True`) + `SigmaOS-recovery-boot` present | Wire `SigmaOS-recovery` into `SigmaOS-ISO` Debian/Arch installers with non-destructive refresh mode |
| **`fwupd` + `firmware-manager`** | UEFI capsule / LVFS firmware updates | `SigmaOS-fwupd` (`local=True`), `SigmaOS-firmware-manager` (registry only) | Check out & implement `SigmaOS-firmware-manager` locally and integrate with `SigmaOS-fwupd` |

---

## 2. Priority Actions for AI Agents

1. **Power & Hybrid GPU (`SigmaOS-system76-power`):** Scaffold and implement power-profile (`battery` / `balanced` / `performance`) and GPU-mode (`integrated` / `hybrid` / `nvidia`) planning with `#![forbid(unsafe_code)]`, `--dry-run`, `--json`, and AAA tests.
2. **ESP Kernel Sync (`SigmaOS-kernelstub`):** Implement atomic `/boot/efi/EFI/SigmaOS-*` kernel/initrd/cmdline sync for `systemd-boot` targets.
3. **Recovery Refresh (`SigmaOS-recovery`):** Add non-destructive OS refresh (reinstall system packages while preserving `/home` and `/etc/crypttab`) to `SigmaOS-recovery` and `SigmaOS-ISO`.
4. **Debian/Mint/Pop!_OS Unified Source UX:** Connect `SigmaOS-mintsources` (`deb822` `.sources`) with `SigmaOS-unattended-upgrades` and `SigmaOS-fwupd`.
