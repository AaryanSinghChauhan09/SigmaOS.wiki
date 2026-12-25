# Competitor Parity & Gap Matrix

> **Last Updated:** 2026-12-23 | **Scope:** SigmaOS Fleet (1,954 local `SigmaOS-*` checkouts, 4,355 `COMPONENTS.toml` entries; 4–7 AI agent skills per `SigmaOS-*` repo)

This page consolidates SigmaOS parity and known gaps against major Linux distributions, BSD operating systems, and capability/microkernel research systems. External projects are referenced strictly as engineering benchmarks; shipped SigmaOS code and UI remain 100% SigmaOS-branded (`GPL-3.0-or-later`).

## 1. Distribution & OS Family Parity Matrix

| OS / Family | Parity Targets | Existing SigmaOS Components | Open Gaps / Roadmap |
|---|---|---|---|
| **Arch Linux & Omarchy** | Rolling `pacman`/`libalpm`, signed overlay, AUR, Hyprland/waybar/theming, Btrfs snapshots | `SigmaOS-ISO`, `SigmaOS-repo`, `SigmaOS-pacman`, `SigmaOS-aur-helper`, `SigmaOS-yay`, `SigmaOS-paru`, `SigmaOS-mkinitcpio`, `SigmaOS-btrfs`, `SigmaOS-theme-*` | Expand `repo.sigmaos` signed binary coverage; end-to-end Calamares-style GUI installer wiring in `SigmaOS-live-installer` |
| **NixOS** | Declarative system configuration, atomic generations/rollback | `SigmaOS-nixos-configuration`, `SigmaOS-declarative-operating-system-configuration` | Full generation switching & store-gc integration with `sigmaos-snapshot` |
| **Debian, Linux Mint, Ubuntu, Pop!_OS, Devuan, Tails, MX** | `trixie` pinning, `deb822` + `signed-by=`, `unattended-upgrades`, `debian/changelog`, `dpkg`, `apt`, `debconf`, `mmdebstrap`, `mint-*`, `ufw`, `apparmor` | `SigmaOS-ISO` (`trixie`, `deb822`, `unattended-upgrades`, `shim-signed`, `timeshift`/`needrestart` APT hooks, `SOURCE_DATE_EPOCH`, PipeWire, ephemeral `/run` creds), `SigmaOS-dpkg*`, `SigmaOS-apt*`, `SigmaOS-debconf`, `SigmaOS-mmdebstrap`, `SigmaOS-pkgs-deb`, `SigmaOS-sbuild`, `SigmaOS-piuparts`, `SigmaOS-autopkgtest`, `SigmaOS-ufw`, `SigmaOS-live-installer`, `SigmaOS-mint-*`, `SigmaOS-timeshift`, `SigmaOS-changelog` (`render-debian`), `SigmaOS-udev`, `SigmaOS-lintian`, `SigmaOS-dkms`, `SigmaOS-fwupd` | See [Debian-And-Derivatives-Gap-Analysis](Debian-And-Derivatives-Gap-Analysis): signed GPG custody for `trixie-sigmaos` + `SHA256SUMS.gpg`; `arm64`/`riscv64` multi-arch ISO ports; local checkouts for `SigmaOS-apparmor`, `SigmaOS-mintupdate`, `SigmaOS-mintinstall`, `SigmaOS-mintsources`, `SigmaOS-mintbackup`, `SigmaOS-lxc`; implemented locally `SigmaOS-bubblewrap` (sandbox planner + `unshare` exec; seccomp/caps pending), `SigmaOS-firejail` (profile parser → bwrap plans), `SigmaOS-system76-power` (`sigmaos-power` sysfs profiles, 11 tests), `SigmaOS-tor`, `SigmaOS-macchanger`, `SigmaOS-apt-cacher-ng`, `SigmaOS-unattended-upgrades` (published), `SigmaOS-cloud-init` (cloud-config engine, 33 tests), `SigmaOS-pve-manager` (nodes/guests/storage/backups, 8 tests) |
| **openSUSE Slowroll, RHEL, Rocky** | `dnf`, `zypper`, `dracut`, `snapper`, `selinux`, `ostree` | `SigmaOS-dnf`, `SigmaOS-zypper`, `SigmaOS-dracut`, `SigmaOS-snapper`, `SigmaOS-archlinux-selinux`, `SigmaOS-ostree`, `SigmaOS-rpm-ostree` | Unify `sigmaos-pm` fallback integration tests across `dnf`/`zypper` |
| **Swappable Init & Seat Mgmt** | `systemd`, `OpenRC`, `runit`, `s6`, `seatd`, `elogind`, `udev` | `SigmaOS-init-systemd`, `SigmaOS-init-openrc`, `SigmaOS-init-runit`, `SigmaOS-udev` (implemented Rust rules engine + CLI) | `SigmaOS-seatd` implemented locally (seat/session daemon, 14 tests, live e2e); `SigmaOS-elogind` implemented locally (loginctl-style manager, 14 tests) |
| **BSD Family** (FreeBSD, OpenBSD, DragonFlyBSD, GhostBSD, HardenedBSD, MidnightBSD, NomadBSD) | `pkg`/`pkgsrc`, `pf`, `mandoc`, `pledge`/`unveil`/Capsicum isolation | `SigmaOS-pkgsrc`, `SigmaOS-pf-firewall`, `SigmaOS-freebsd-kernel`, `SigmaOS-openbsd-kernel`, `SigmaOS-netbsd-kernel`, `SigmaOS-bsd-dragonfly`, `SigmaOS-ghostbsd` | `SigmaOS-mandoc` implemented locally (roff/man/mdoc → text+HTML renderer, 33 tests, verified on real man pages); cross-platform BSD kernel/userland CI |
| **Microkernel & Capability OSes** (Redox, seL4, Tock, Fuchsia, WASI) | Userspace drivers, scheme IPC, capability tokens, WASI sandboxing | `SigmaOS-kernel`, `SigmaOS-wasm`, `SigmaOS-container-runtime` | Capability token revocation proofs & WASI 0.2 component sandboxing |
| **Offline-First Web Suite** | Office, BI, Craft, ETL, Notebooks, App Environments | `SigmaOS-office-web`, `SigmaOS-office`, `SigmaOS-betteroffice`, `SigmaOS-genoffice`, `SigmaOS-ilovepdf`, `SigmaOS-webapp-manager` | IndexedDB large-attachment storage & offline WASM workers |

## 2. Repository Publication Status

The earlier GitHub content-creation rate limit (`403`) has been resolved; all previously queued repositories are now published:

1. All `SigmaOS-*` repositories are **public** with Wikis enabled (private repos were normalized fleet-wide on 2026-12-19).
2. Formerly queued local implementations are live on GitHub: `SigmaOS-mesg`, `SigmaOS-msgfmt`, `SigmaOS-script`, `SigmaOS-timer2`, `SigmaOS-wall`, `SigmaOS-chfn`.
3. `SigmaOS-pinky` is implemented and its GitHub repository is live (finger(1)-compatible user information reporter).
4. Implemented locally (pending GitHub publish, rate-limited): `SigmaOS-seatd`, `SigmaOS-mandoc`, `SigmaOS-cloud-init`, plus the sandbox/power/tor/firejail/apt-cacher-ng/macchanger/firmware-manager/text-editor/files/disk/notify/power/media-player/image-viewer/archive/packages set. All named gaps now implemented locally (pending GitHub publish): `SigmaOS-seatd`, `SigmaOS-elogind`, `SigmaOS-mandoc`, `SigmaOS-pve-manager`, `SigmaOS-cloud-init`; remaining: `SigmaOS-ufw`; see `DISTRO_INSPIRATION_PLAN.md` for the wave-2 gap analysis.

## 3. User-Journey Release Gates & Hardware Compatibility

Completion is measured by end-to-end user journeys rather than repository count:
1. **Flagship vs. Secondary Base:** Arch/Hyprland (`SigmaOS-ISO` `archiso`) remains the flagship rolling release; Debian `trixie`/XFCE (`build_debian_live.sh`) is the secondary installable derivative track — installer e2e green on BIOS+UEFI and ISO byte-reproducible; remaining gates are signed overlay publish and upgrade-path testing.
2. **Release Gates:** Repeatable install → first-boot → network → signed package install/update → driver setup → snapshot rollback in automated QEMU tests (`qemu_iso_boot.sh`, `qemu_installer_e2e.sh`).
3. **Hardware Compatibility Matrix (Verified):**
   - `x86_64` QEMU UEFI + BIOS (`OVMF_CODE_4M.fd` / SeaBIOS): live ISO boot verified; Debian trixie installer e2e green on both firmwares (BIOS `50845221369`, UEFI `51259805934`, matrix `51264858658`).
   - Bare-metal GPU/Wi-Fi/Secure Boot/ARM64: staged via `SigmaOS-mint-drivers`, `SigmaOS-ISO`, and `SigmaOS-udev`; hardware sign-off tracked per milestone.
