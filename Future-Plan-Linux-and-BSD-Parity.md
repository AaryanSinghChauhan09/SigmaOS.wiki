# Future Plan: Linux & BSD Distro Parity and Swappable Stack

> **Repo Quota Note (2026-12-07):** GitHub repository creation returned `GraphQL: You have created too many repositories, too quickly` at 1,693 public repositories. Per SigmaOS policy, new missing components are staged locally in `sigmaos-work/` and documented in this consolidated Linux & BSD future plan until the GitHub creation window resets.

## 1. Staged Local Components Ready to Publish
- **`SigmaOS-theme-set`** (`sigmaos-work/SigmaOS-theme-set`): Native zero-dependency Rust `.theme` parser, hex validator, and CSS/env generator (`#![forbid(unsafe_code)]`, 3/3 AAA tests passing, registered in `COMPONENTS.toml`). Ready to push to `AaryanSinghChauhan09/SigmaOS-theme-set` once GitHub repo creation quota resets.

## 2. Swappable Stack Architecture
SigmaOS separates mechanism from policy via `COMPONENT.toml` contracts and `tools-sigmaos.sh` interconnects so every layer is swappable:
- **Kernel**: Arch stock, LTS, Hardened, or BSD-track kernels.
- **Init System**: `systemd`, OpenRC, `runit`, `s6`.
- **Display Server & DE/WM**: Wayland (Hyprland, Sway, River), X11, Deskland.
- **Package Authority**: `pacman` / `sigmaos-pm`, NixOS-style declarative generations (`SigmaOS-declarative-operating-system-configuration`), and multi-distro fallback (`apt`, `dnf`, `zypper`).
- **Bootloader & Recovery**: GRUB, `systemd-boot`, Limine, Btrfs snapshot rollback (`sigmaos-snapshot`, `SigmaOS-fallback-boot`).

## 3. Linux Distro Parity & Fallback Roadmap
| Target Distro | Parity & Fallback Focus | Existing / Planned Component |
| :--- | :--- | :--- |
| **Arch & Omarchy** | Live ISO, `.theme` engine, fuzzy launcher, update/overlay parity | `SigmaOS-ISO`, `SigmaOS-omarchy-menu`, `SigmaOS-theme-set` |
| **NixOS** | Declarative system config & generation rollback | `SigmaOS-declarative-operating-system-configuration`, `SigmaOS-nixos-configuration` |
| **Debian / Mint / Ubuntu** | `apt`/`dpkg` compat, PAM/nsswitch/sysctl parity, fallback boot | `SigmaOS-apt`, `SigmaOS-debian-compat`, `SigmaOS-fallback-boot` |
| **openSUSE Slowroll** | `zypper` + `transactional-update` atomic snapshot bridge | Planned: `SigmaOS-slowroll-compat` (staged after quota reset) |
| **RHEL / Rocky Linux** | `dnf`/RPM spec parity, SELinux policy profiles | `SigmaOS-dnf`, `SigmaOS-kernel-rhel`, `SigmaOS-kernel-rocky` |

## 4. BSD Family Roadmap
Building on existing `SigmaOS-bsd-*` components (`free`, `open`, `dragonfly`, `ghost`, `hardened`, `midnight`, `nomad`, `ports`):
- **FreeBSD / GhostBSD / NomadBSD**: ZFS boot environments (`bectl`-style integration with `sigmaos-snapshot`) and `pkg` wrapper parity.
- **OpenBSD / HardenedBSD**: `pledge`/`unveil`-inspired sandbox profiles (`SigmaOS-sandbox`) and `doas` privilege escalation parity.
- **DragonFlyBSD / MidnightBSD**: HAMMER2 snapshot concepts and `mports` metadata bridge.

## 5. Logging & Error-Tracking Plan
- Standardize structured logging (`env_logger` / JSON-lines under `$XDG_STATE_HOME/sigmaos/logs/`) across all Rust and Bash components.
- Surface fleet-wide diagnostics via `SigmaOS-doctor` and `make verify` (`registry-audit`, `consolidation-audit`, `lint`, `doctor`).
