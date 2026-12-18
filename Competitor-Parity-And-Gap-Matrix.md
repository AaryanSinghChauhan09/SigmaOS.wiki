# Competitor Parity & Gap Matrix

> **Last Updated:** 2026-12-17 | **Scope:** SigmaOS Fleet (1,945 local `SigmaOS-*` repositories, 1,939 on GitHub)

This page consolidates SigmaOS parity and known gaps against major Linux distributions, BSD operating systems, and capability/microkernel research systems. External projects are referenced strictly as engineering benchmarks; shipped SigmaOS code and UI remain 100% SigmaOS-branded (`GPL-3.0-or-later`).

## 1. Distribution & OS Family Parity Matrix

| OS / Family | Parity Targets | Existing SigmaOS Components | Open Gaps / Roadmap |
|---|---|---|---|
| **Arch Linux & Omarchy** | Rolling `pacman`/`libalpm`, signed overlay, AUR, Hyprland/waybar/theming, Btrfs snapshots | `SigmaOS-ISO`, `SigmaOS-repo`, `SigmaOS-pacman`, `SigmaOS-aur-helper`, `SigmaOS-yay`, `SigmaOS-paru`, `SigmaOS-mkinitcpio`, `SigmaOS-btrfs`, `SigmaOS-theme-*` | Expand `repo.sigmaos` signed binary coverage; end-to-end Calamares-style GUI installer wiring in `SigmaOS-live-installer` |
| **NixOS** | Declarative system configuration, atomic generations/rollback | `SigmaOS-nixos-configuration`, `SigmaOS-declarative-operating-system-configuration` | Full generation switching & store-gc integration with `sigmaos-snapshot` |
| **Debian, Linux Mint, Ubuntu, Pop!_OS, Devuan, Tails, MX** | `trixie` pinning, `deb822` + `signed-by=`, `unattended-upgrades`, `debian/changelog`, `dpkg`, `apt`, `debconf`, `mmdebstrap`, `mint-*`, `ufw`, `apparmor` | `SigmaOS-ISO` (`trixie`, `deb822`, `unattended-upgrades`, `SOURCE_DATE_EPOCH`, PipeWire, ephemeral `/run` creds), `SigmaOS-dpkg*`, `SigmaOS-apt*`, `SigmaOS-debconf`, `SigmaOS-mmdebstrap`, `SigmaOS-live-installer`, `SigmaOS-mint-*`, `SigmaOS-timeshift`, `SigmaOS-changelog` (`render-debian`), `SigmaOS-udev`, `SigmaOS-apparmor` | Add `SigmaOS-ufw` (queued for repo creation when GitHub quota refills); `sbuild`/`lintian`/`piuparts` `.deb` overlay (`trixie-sigmaos`) + QEMU Debian full-install-to-first-boot CI |
| **openSUSE Slowroll, RHEL, Rocky** | `dnf`, `zypper`, `dracut`, `snapper`, `selinux`, `ostree` | `SigmaOS-dnf`, `SigmaOS-zypper`, `SigmaOS-dracut`, `SigmaOS-snapper`, `SigmaOS-archlinux-selinux`, `SigmaOS-ostree`, `SigmaOS-rpm-ostree` | Unify `sigmaos-pm` fallback integration tests across `dnf`/`zypper` |
| **Swappable Init & Seat Mgmt** | `systemd`, `OpenRC`, `runit`, `s6`, `seatd`, `elogind`, `udev` | `SigmaOS-init-systemd`, `SigmaOS-init-openrc`, `SigmaOS-init-runit`, `SigmaOS-udev` (implemented Rust rules engine + CLI) | Add `SigmaOS-seatd` & `SigmaOS-elogind` (queued for repo creation when GitHub quota refills) |
| **BSD Family** (FreeBSD, OpenBSD, DragonFlyBSD, GhostBSD, HardenedBSD, MidnightBSD, NomadBSD) | `pkg`/`pkgsrc`, `pf`, `mandoc`, `pledge`/`unveil`/Capsicum isolation | `SigmaOS-pkgsrc`, `SigmaOS-pf-firewall`, `SigmaOS-freebsd-kernel`, `SigmaOS-openbsd-kernel`, `SigmaOS-netbsd-kernel`, `SigmaOS-bsd-dragonfly`, `SigmaOS-ghostbsd` | Add `SigmaOS-mandoc` (queued for repo creation); cross-platform BSD kernel/userland CI |
| **Microkernel & Capability OSes** (Redox, seL4, Tock, Fuchsia, WASI) | Userspace drivers, scheme IPC, capability tokens, WASI sandboxing | `SigmaOS-kernel`, `SigmaOS-wasm`, `SigmaOS-container-runtime` | Capability token revocation proofs & WASI 0.2 component sandboxing |
| **Offline-First Web Suite** | Office, BI, Craft, ETL, Notebooks, App Environments | `SigmaOS-office-web`, `SigmaOS-office`, `SigmaOS-betteroffice`, `SigmaOS-genoffice`, `SigmaOS-ilovepdf`, `SigmaOS-webapp-manager` | IndexedDB large-attachment storage & offline WASM workers |

## 2. GitHub Quota & Pending Repository Queue

GitHub's content-creation secondary rate limit (`403`) is currently active on `AaryanSinghChauhan09`. Per SigmaOS fleet policy:
1. All private `SigmaOS-*` repositories (`SigmaOS-dpkg-deb`, `SigmaOS-chsh`) were made **public** with Wikis enabled.
2. Implementations for existing placeholder repos are being delivered in-place (e.g., `SigmaOS-udev` upgraded from placeholder to a tested Rust `#![forbid(unsafe_code)]` crate).
3. The following local/planned repositories are queued for GitHub creation once quota refills:
   - **Local implemented repos pending GitHub remote creation (6):** `SigmaOS-mesg`, `SigmaOS-msgfmt`, `SigmaOS-pinky`, `SigmaOS-script`, `SigmaOS-timer2`, `SigmaOS-wall` (`SigmaOS-chfn` created & pushed to `origin/main`).
   - **Missing Linux/BSD distro components queued (4):** `SigmaOS-seatd`, `SigmaOS-elogind`, `SigmaOS-ufw`, `SigmaOS-mandoc`

## 3. User-Journey Release Gates & Hardware Compatibility

Completion is measured by end-to-end user journeys rather than repository count:
1. **Flagship vs. Secondary Base:** Arch/Hyprland (`SigmaOS-ISO` `archiso`) remains the flagship rolling release; Debian `trixie`/XFCE (`build_debian_live.sh`) is the secondary installable derivative track until its installer and upgrade QEMU gates match.
2. **Release Gates:** Repeatable install → first-boot → network → signed package install/update → driver setup → snapshot rollback in automated QEMU tests (`qemu_iso_boot.sh`, `qemu_installer_e2e.sh`).
3. **Hardware Compatibility Matrix (Verified):**
   - `x86_64` QEMU UEFI + BIOS (`OVMF_CODE_4M.fd` / SeaBIOS): live ISO boot verified.
   - Bare-metal GPU/Wi-Fi/Secure Boot/ARM64: staged via `SigmaOS-mint-drivers`, `SigmaOS-ISO`, and `SigmaOS-udev`; hardware sign-off tracked per milestone.
