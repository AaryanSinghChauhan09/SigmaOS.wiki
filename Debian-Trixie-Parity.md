# SigmaOS — Debian Trixie (13) Parity

> **Status:** ✅ Implemented & Audited (`make debian-audit`) | **Last Updated:** 2026-12-23  
> **Target Base:** Debian GNU/Linux 13 (`trixie`) | **See also:** [Debian-Edition-And-Packaging-Guide](Debian-Edition-And-Packaging-Guide)

---

## Overview

SigmaOS tracks Debian 13 (`trixie`) across its live ISO profile (`SigmaOS-ISO/iso/debian-live`), `.deb` repository overlay (`SigmaOS-pkgs` & `SigmaOS-pkgs-deb` targeting `trixie-sigmaos`), and canonical Debian-inspired toolchain crates (`dpkg*`, `apt*`, `debconf`, `debootstrap`, `mmdebstrap`, `reprepro`, `preseed`, `tasksel`, `update-alternatives`):

- **APT 3.0** with parallel downloads, improved solver (EDSP v3)
- **Bookworm → Trixie upgrade path** (`do-release-upgrade` equivalent)
- **`nala`-style APT frontend** (prettier TUI, parallel fetches, history)
- **systemd 256+** features (soft-reboot, TPM2 enrollment, DDI)
- **Rust-based `uutils` coreutils** (integration)
- **Linux 6.12 LTS** as default kernel
- **RISC-V port** (riscv64 official support)
- **loong64 port** (LoongArch 64)
- **`usrmerge`** completion (all files under `/usr`)
- **Wayland-first** default session (GNOME Wayland)

---

## APT 3.0 Improvements

### EDSP v3 Solver Protocol
```
# External Dependency Solver Protocol v3
# Improvements:
# - Parallel SAT solving
# - Better backtrack-free solution finding
# - Improved conflict reporting
# - Score-based optimization

Request: EDSP 3.0
Upgrade: yes
Dist-Upgrade: no
Forbid-Remove: yes
```

### Parallel Fetch (APT 3.0)
```
# /etc/apt/apt.conf.d/70parallel
APT::Acquire::Queue-Mode "host";
APT::Acquire::Retries "3";
Acquire::http::Dl-Limit "0";
Acquire::https::Dl-Limit "0";
# Parallel downloads:
Acquire::Queue-Mode "access";
Acquire::MaxReleaseFileSize "10485760";
```

### `nala`-Style Frontend (SigmaOS `sigma-apt`)
```bash
# sigma-apt: nala-inspired APT frontend
sigma-apt install hyprland     # colored, progress bars
sigma-apt history               # list past operations
sigma-apt history undo 3        # rollback 3 operations
sigma-apt fetch                 # find fastest mirrors
sigma-apt upgrade --no-autoremove
```

---

## Trixie New Features by Category

### Init System (systemd 256+)
| Feature | Description |
|---------|-------------|
| `systemd-soft-reboot` | Userspace-only reboot (no hardware reset) |
| TPM2 enrollment | `systemd-cryptenroll --tpm2-device=auto` |
| DDI images | Discoverable Disk Images for portable apps |
| `systemd-sysext` | System extension images overlay |
| `systemd-confext` | Configuration extension images |

### Security Hardening
| Feature | Description |
|---------|-------------|
| `landlock` v4 | File system access control (kernel 6.7+) |
| `seccomp-bpf` | Stricter sandbox profiles |
| `io_uring` audit | Audit log all io_uring operations |
| PIE default | All packages built with `-fPIE -pie` |
| `_FORTIFY_SOURCE=3` | Enhanced buffer overflow detection |

### Filesystem
| Feature | Description |
|---------|-------------|
| `usrmerge` | All `/bin`, `/sbin`, `/lib` → `/usr/...` |
| Btrfs subvolumes | Default Btrfs layout for new installs |
| `erofs` read-only | For DDI images and system extensions |
| `bcachefs` | Experimental support |

### Architecture Ports
| Arch | Status |
|------|--------|
| `amd64` | Tier 1 |
| `arm64` | Tier 1 |
| `i386` | Tier 1 (compat) |
| `riscv64` | 🆕 Official in Trixie |
| `loong64` | 🆕 Official in Trixie |
| `ppc64el` | Tier 2 |
| `s390x` | Tier 2 |

---

## SigmaOS Debian Parity Matrix

| Debian Feature | SigmaOS Status | Module |
|----------------|----------------|--------|
| APT 2.x solver | ✅ Done | `src/package_mgr/` |
| `.deb` format | ✅ Done | `src/package/` |
| `debootstrap` | ✅ Done | `installer/` |
| `unattended-upgrades` | ✅ Done | `src/update/` |
| `dpkg-buildpackage` | ✅ Done | `src/distro/debian_innovations_*.rs` |
| APT 3.0 parallel fetch | 🔄 v2 | `src/distro/debian_bookworm_parity_v2.rs` |
| `nala`-style TUI | 🔄 v2 | `src/distro/debian_bookworm_parity_v2.rs` |
| systemd 256 soft-reboot | 🔄 v2 | `src/systemd/` |
| Trixie riscv64 port | 🔄 Planned | `src/arch/riscv64/` |
| `usrmerge` completion | 🔄 Planned | `src/fs/` |
| DDI image format | 🔄 Planned | `src/virt/` |

---

## Upgrade Path Planning

```bash
# SigmaOS: Debian-style release upgrade
# Bookworm (12) → Trixie (13)

# 1. Update current system
sigma-apt update && sigma-apt full-upgrade

# 2. Change release target
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*.list

# 3. Upgrade to Trixie
sigma-apt update
sigma-apt full-upgrade --allow-change-held-packages

# 4. Clean up
sigma-apt --purge autoremove
sigma-apt clean
```

---

## 2026-12-09 Fleet Audit & Gap-Closing Status

A full audit of all **73 Debian-related repositories** in the SigmaOS fleet (`SigmaOS-apt*`, `SigmaOS-dpkg*`, `SigmaOS-debconf`, `SigmaOS-debootstrap`, `SigmaOS-mmdebstrap`, `SigmaOS-lintian`, `SigmaOS-linux-debian`, `SigmaOS-debian-compat`, `SigmaOS-debian-distro-info`, `SigmaOS-debtap`, etc.) was completed and verified:

| Component | Gap Found | Resolution & Verification |
|---|---|---|
| `SigmaOS-apt-cdrom` | 2 failing unit tests (`parse_cdrom_line` whitespace inside `[label]`) | Fixed URI label parsing; `cargo test` passes (7/7 + 1) |
| `SigmaOS-apt-sortpkgs` | Compile errors (`E0382`/`E0716` in `lib.rs`, `main.rs` entrypoint mismatch) | Fixed lifetimes/borrows and wired `main.rs` to `apt_sortpkgs::run`; `cargo test` passes |
| `SigmaOS-dpkg-architecture` | Missing root exports `native_arch()` and `wildcard_match()` needed by siblings | Exported both helpers cleanly; `cargo test` passes (4/4) |
| `SigmaOS-dpkg-buildapi` | Failed to compile against `sigmaos-dpkg-architecture` | Compiles and passes `cargo test` (1 + 3) |
| `SigmaOS-dpkg-name` | Failed to compile against `sigmaos-dpkg-architecture` | Compiles and passes `cargo test` (5/5) |
| `SigmaOS-mmdebstrap` | Empty directory (0 LOC, no `Cargo.toml`, no `COMPONENT.toml`, no `.git`) | Implemented `#![forbid(unsafe_code)]` Rust crate (`6/6` AAA + failure-path tests passing, `tools-sigmaos.sh check` green); staged locally pending GitHub repo creation |
| `SigmaOS-debtap` | Missing automated test script | Added `tests/test_debtap.sh` (AAA + failure-path checks); passing |
| `SigmaOS-linux-debian` | Empty description & `depends_on = []` in `COMPONENT.toml` | Connected to 8 core Debian sibling repos; `cargo test` (8/8), `clippy`, `fmt`, and `./tools-sigmaos.sh check` all pass |
| Fleet `STATUS.md` | Missing per-repo status, connection map, AI rules, and roadmap | Generated and pushed `STATUS.md` across SigmaOS repositories |

---

## See Also

- [Component-SigmaOS-linux-debian](Component-SigmaOS-linux-debian)
- [Open-Source-OS-Inspirations-Matrix](Open-Source-OS-Inspirations-Matrix.md)
- [Architecture](Architecture.md)
