# Pop!_OS Parity & Gap Analysis

> **Last Updated:** 2026-12-24 | **Scope:** SigmaOS vs. Pop!_OS (Debian/Ubuntu-based workstation & laptop engineering benchmarks)

This page tracks concrete engineering lessons and gaps between SigmaOS and **Pop!_OS**, complementing [Debian-And-Derivatives-Gap-Analysis](Debian-And-Derivatives-Gap-Analysis) and [Competitor-Parity-And-Gap-Matrix](Competitor-Parity-And-Gap-Matrix).

---

## 1. Pop!_OS Benchmark vs. SigmaOS Current State

| Pop!_OS Component / Feature | Purpose | Current SigmaOS State | Gap / Next Step for AI Agents |
|---|---|---|---|
| **COSMIC / `pop-shell`** | Rust-based Wayland compositor (`cosmic-comp`), panel/dock/launcher, and keyboard-driven auto-tiling | Hyprland/Wayland on Arch flagship (`SigmaOS-ISO`); XFCE on Debian `trixie` live ISO | `SigmaOS-cosmic`, `SigmaOS-cosmic-comp`, `SigmaOS-cosmic-panel`, `SigmaOS-pop-shell` not yet created; document tiling/Wayland parity in `SigmaOS-desktop` / `SigmaOS-hyprland` |
| **`system76-power`** | Hybrid/integrated/compute/NVIDIA GPU switching, battery/balanced/performance power profiles | `SigmaOS-system76-power` implemented & published (`sigmaos-power get/set/gpu/auto/daemon`, `--dry-run`/`--json`/`--sysroot`; `22/22` AAA tests) | PRIME render-offload env + non-ACPI vendor fallbacks remain |
| **`kernelstub`** | Automatic `systemd-boot` / EFI System Partition kernel & initrd entry syncing (no `grub-mkconfig` fragility) | `SigmaOS-kernelstub` implemented & published (`sigmaos-kernelstub sync/entries/prune`, atomic tmp+rename, `--dry-run`/`--json`; `21/21` AAA tests) | `loader.conf` + UKI + BLS Type #2 remain |
| **`popsicle`** | Multi-drive parallel USB image flasher with SHA-256 verification | **`SigmaOS-popsicle` implemented locally (`2/2` AAA tests)** alongside `SigmaOS-mintstick` + `SigmaOS-live-usb-builder` | Wire `udev` removable-drive discovery + GTK4 UI and publish after `createRepository` cooldown |
| **`repoman`** | Clean GUI/CLI for APT/PPA/`deb822` sources and Flatpak remotes | **`SigmaOS-repoman` implemented locally (`2/2` AAA tests)** alongside `SigmaOS-mintsources` (`21` tests) + `SigmaOS-apt-mint` | Unify GUI source editor with `SigmaOS-mintsources` and publish after `createRepository` cooldown |
| **`hidpi-daemon`** | Mixed-DPI Wayland/X11 per-display scaling & fractional scaling | **`SigmaOS-hidpi-daemon` implemented locally (`2/2` AAA tests)** alongside compositor configs in `SigmaOS-desktop` | Wire live DRM/Wayland hotplug listener and publish after `createRepository` cooldown |
| **Recovery Partition (`systemd-boot` + squashfs)** | Boot-time refresh-install recovery partition preserving `/home` | `SigmaOS-recovery` (`local=True`) + `SigmaOS-recovery-boot` present | Wire `SigmaOS-recovery` into `SigmaOS-ISO` Debian/Arch installers with non-destructive refresh mode |
| **`fwupd` + `firmware-manager`** | UEFI capsule / LVFS firmware updates | `SigmaOS-fwupd`, `SigmaOS-firmware-manager` (implemented locally; GitHub repo pending rate-limit cooldown) | Next: LVFS metadata cache, scheduled auto-update mode, GUI/TUI frontend |

---

## 2. Priority Actions for AI Agents

1. ~~**Power & Hybrid GPU (`SigmaOS-system76-power`)**~~ — **done & published**: `sigmaos-power` CLI + sysfs model shipped (`22/22` AAA tests, fixture-verified); next: PRIME offload env, non-ACPI fallbacks, systemd unit.
2. ~~**ESP Kernel Sync (`SigmaOS-kernelstub`)**~~ — **done & published**: atomic tmp+rename ESP sync + Type #1 entries + pruning shipped (`21/21` AAA tests, fixture-verified); next: loader.conf, UKI, Type #2.
3. **Recovery Refresh (`SigmaOS-recovery`):** Add non-destructive OS refresh (reinstall system packages while preserving `/home` and `/etc/crypttab`) to `SigmaOS-recovery` and `SigmaOS-ISO`.
4. **Debian/Mint/Pop!_OS Unified Source UX:** Connect `SigmaOS-mintsources` (`deb822` `.sources`) with `SigmaOS-unattended-upgrades` and `SigmaOS-fwupd`.
