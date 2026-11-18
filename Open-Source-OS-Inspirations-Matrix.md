# SigmaOS — Open-Source OS Inspirations Matrix (Master Reference)

> **Updated:** 2026-11-18 | Covers: Arch Linux, Omarchy Linux, Debian, Gentoo, Fedora, OpenBSD, FreeBSD

---

## Overview

SigmaOS synthesizes the best design principles from leading open-source operating systems into one sovereign, production-grade OS substrate. This page is the master reference for what has been implemented and what is planned.

```
Inspirations Hierarchy:
  Arch Linux     → Rolling release, ALPM/pacman, AUR, makepkg, minimalism
  Omarchy Linux  → Hyprland/Wayland, Wallust, Waybar, multi-repo model, omakase curation
  Debian GNU/Linux → APT/dpkg, stability, universal OS philosophy, debootstrap
  Gentoo Linux   → USE flags, Portage/emerge, source compilation, hardened toolchain
  Linux Mint     → Ergonomic UX, Cinnamon, XApps, mintinstall, mintupdate
  FreeBSD        → Capsicum, jails, ZFS, ports, GEOM, dtrace
  OpenBSD        → pledge/unveil, W^X, secure defaults, LibreSSL, pf firewall
```

---

## Arch Linux Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| Rolling release model | ✅ | `src/distro/arch_linux_advancements_v38_pr.rs` |
| pacman ALPM package manager | ✅ | `src/bin/sigma_pkg.rs`, `scripts/sigpkg/` |
| AUR (Arch User Repository) bridge | ✅ | `sigpkg aur <query>` via RPC v5 |
| `makepkg` / PKGBUILD format | ✅ | `src/distro/arch_linux_missing_components_v63_pr.rs` |
| mkinitcpio hooks pipeline | ✅ | `etc/mkinitcpio.conf` |
| `checkupdates` safe update check | ✅ | `src/distro/arch_complete_parity_suite.rs` |
| `paccache` cache pruner | ✅ | `src/distro/arch_complete_parity_suite.rs` |
| `pactree` dependency viewer | ✅ | `src/distro/arch_complete_parity_suite.rs` |
| `rankmirrors` latency benchmark | ✅ | `src/distro/arch_complete_parity_suite.rs` |
| `pacman.conf` ParallelDownloads | ✅ | `etc/pacman.conf` |
| Arch Linux ALPM version comparison | ✅ | `src/distro/arch_gap_closure.rs` |
| Topological dependency resolver | ✅ | `src/distro/arch_complete_parity_suite.rs` |
| pacman 7.0 `--json` output | 🔄 Planned | `src/distro/arch_pacman_v7_bridge.rs` |
| Arch Boxes (VM images) | ✅ | `src/distro/arch_boxes.rs` |
| CachyOS scheduler patches (BORE/EEVDF) | ✅ | `src/kernel/bore.rs` |

---

## Omarchy Linux Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| Hyprland dynamic tiling compositor | ✅ | `src/omarchy/` |
| Wallust wallpaper-driven theming | ✅ | `src/distro/omarchy_dotfiles.rs` |
| Waybar/Quickshell status bar | ✅ | `src/bar_widgets/`, `src/quickshell/` |
| Starship prompt | ✅ | `src/shell/` |
| Fish/Zsh syntax highlighting | ✅ | `src/shell/` |
| Aether.nvim Neovim IDE | ✅ | `src/omarchy/omarchy_advanced_parity.rs` |
| Alacritty/Kitty GPU terminal | ✅ | `src/omarchy/omarchy_app_ecosystem.rs` |
| `omarchyup` update pipeline | ✅ | `src/distro/omarchy_update_pipeline_synthesis.rs` |
| Multi-repo (1 repo/component) model | ✅ | `COMPONENTS.toml` + `scripts/sigma_hub.sh` |
| Omakase curated app selection | ✅ | `src/distro/omarchy_omakase_ultimate_parity.rs` |
| `omarchyup` → `sigmaosup` alias | ✅ | `install.sh` |
| Hyprland 0.45 gestures/blur | 🔄 v35 | `src/distro/omarchy_v35_hyprland_v2.rs` |

---

## Debian GNU/Linux Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| APT package manager | ✅ | `src/package_mgr/` |
| dpkg database | ✅ | `src/distro/debian_innovations_*.rs` |
| `.deb` package format | ✅ | `src/package/` |
| `debootstrap` bootstrap | ✅ | `installer/` |
| Debian stable/testing/sid model | ✅ | `src/distro/additional_linux_bsd_components.rs` |
| `apt-cache depends` resolver | ✅ | `scripts/sigma_hub.sh depends` |
| Debian 13 (Trixie) features | 🔄 v2 | `src/distro/debian_bookworm_parity_v2.rs` |
| unattended-upgrades | ✅ | `src/update/` |
| UFW firewall integration | ✅ | `src/security/` |

---

## Gentoo Linux Inspirations 🔄

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| USE flags system | ✅ | `src/distro/gentoo_inspirations.rs` |
| `emerge` world-update | ✅ | `src/distro/gentoo.rs` |
| Portage tree / ebuild metadata | ✅ | `src/distro/sovereign_gentoo_gap_closure_pr_engine.rs` |
| ACCEPT_KEYWORDS mask mechanism | ✅ | `src/distro/gentoo_inspirations.rs` |
| `equery` package querier | ✅ | `src/distro/gentoo.rs` |
| Hardened SSP/PIE/RELRO toolchain | ✅ | `src/security/` |
| OpenRC init compatibility | ✅ | `src/init/` |
| Musl libc minimal builds | ✅ | `Cargo.toml` features |
| Advanced Portage dep resolver | 🔄 v2 | `src/distro/gentoo_v2_portage_advanced.rs` |
| Stage3 tarball bootstrapping | 🔄 Planned | `src/distro/gentoo_stage3_bootstrap.rs` |
| Distcc distributed compilation | 🔄 Planned | `src/distro/gentoo_distcc.rs` |
| `dispatch-conf` config updates | 🔄 Planned | `src/distro/gentoo_dispatch_conf.rs` |

---

## Linux Mint Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| Cinnamon desktop environment | ✅ | `src/cinnamon/` |
| XApps (xed, xreader, xviewer) | ✅ | `src/distro/linuxmint_inspirations.rs` |
| `mintinstall` software manager | ✅ | `src/mintinstall/` |
| `mintupdate` update manager | ✅ | `src/mintupdate/` |
| `mintstick` USB formatter | ✅ | `src/mintstick/` |
| `Warpinator` file transfer | ✅ | `src/warpinator/` |
| Nemo file manager | ✅ | `src/nemo/` |
| Desklets manager | ✅ | `src/desklet_manager/` |

---

## FreeBSD Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| Capsicum capability framework | ✅ | `src/kernel/capsicum.rs` |
| BSD Jails isolation | ✅ | `src/kernel/bsd_jail.rs` |
| ZFS filesystem | ✅ | `src/kernel/` |
| FreeBSD Ports-style builds | ✅ | `src/distro/` |
| GEOM block layer | ✅ | `src/storage/` |
| DTrace tracing framework | ✅ | `src/tracing/` |
| pf packet filter | ✅ | `src/net/` |

---

## OpenBSD Inspirations ✅

| Feature | Status | SigmaOS Module |
|---------|--------|----------------|
| `pledge` syscall restriction | ✅ | `src/kernel/pledge.rs` |
| `unveil` filesystem scoping | ✅ | `src/security/` |
| W^X memory hardening | ✅ | `src/kernel/` |
| LibreSSL TLS | ✅ | `src/net/` |
| `pf` firewall | ✅ | `src/net/` |

---

## Planned Innovations (v35+)

| Feature | Source Inspiration | Priority |
|---------|-------------------|----------|
| Nix-style functional package management | NixOS | High |
| Declarative system config (`.nix`-equivalent) | NixOS | High |
| `ostree` / image-based updates | Fedora Silverblue | Medium |
| Secure Boot with shim + MOK | Fedora/Ubuntu | High |
| Wayland XWayland bridge improvements | wlroots | High |
| GPU passthrough (VFIO/IOMMU) | Arch + QEMU | Medium |
| systemd-boot UKI (Unified Kernel Image) | Fedora | Medium |
| AppArmor profile generator | Ubuntu | Low |
| Flathub Flatpak integration | Fedora/Mint | High |

---

## See Also

- [Architecture](Architecture.md)
- [Arch Linux Gap Closure Plan](arch-linux-gap-closure-plan.md)
- [Component Registry](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/main/COMPONENTS.toml)
- [Hub CLI Reference](Hub-CLI.md)
