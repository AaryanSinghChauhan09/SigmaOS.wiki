# SigmaOS-linux-arch

This page documents the `SigmaOS-linux-arch` component in the SigmaOS ecosystem.

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-linux-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-linux-arch)

## Description

The official Arch Linux compatibility layer and ALPM tooling suite for SigmaOS. Provides standalone binary `sigmaos-arch` and library bindings for native package management, dependency resolution, initramfs generation, and rolling release parity.

## Subsystems & Features

- **Pacman & ALPM Engine (`pacman`):**
  - Full version comparison logic (`AlpmVersion`) adhering to libalpm epoch, pkgver, and pkgrel specs.
  - Dependency constraint evaluation (`AlpmDependency`) supporting `=`, `>=`, `<=`, `>`, `<`.
  - Topological transaction solver (`AlpmTransaction`) guaranteeing ordered install and remove sequences.
  - Native Arch sync database (`.db`) and package info (`desc`) parser (`ArchPackageDesc`).
- **Arch Contrib Utilities (`contrib`):**
  - `checkupdates`: Safe pending upgrade detection without root database synchronization.
  - `paccache`: Cache cleaner enforcing retention policies (keeping latest *N* versions).
  - `pactree`: Forward and reverse dependency tree graph traversal.
  - `rankmirrors`: Mirrorlist benchmark and latency-based ranking.
- **Initramfs Hook Solver (`mkinitcpio`):**
  - Hook dependency solver validating ordering (`base`, `udev`, `autodetect`, `modconf`, `block`, `filesystems`, `fsck`).
  - Automatic CPU microcode prepend detection (`boot/intel-ucode.img`, `boot/amd-ucode.img`).
- **Declarative Installer (`archinstall`):**
  - Automated BTRFS subvolume layout generation (`@`, `@home`, `@snapshots`, `@var_log`).
  - Deterministic `/etc/fstab` generation with mount options and UUIDs.
- **Security Audit (`audit`):**
  - Arch Security Advisory (ASA) CVE scanner auditing installed packages against known vulnerabilities.

## CLI Executable (`sigmaos-arch`)

```bash
# Full rolling upgrade plan
sigmaos-arch pacman -Syu

# Package search and info
sigmaos-arch pacman -Ss <query>
sigmaos-arch pacman -Si <pkg>

# Contrib utilities
sigmaos-arch checkupdates
sigmaos-arch paccache -k 2
sigmaos-arch pactree hyprland
sigmaos-arch rankmirrors
sigmaos-arch mkinitcpio
sigmaos-arch archinstall
sigmaos-arch doctor
```

## Architecture & Verification

- **Language:** Rust (Zero external runtime dependencies; pure `#![forbid(unsafe_code)]`).
- **Tests:** 16 comprehensive unit tests passing with 0 warnings.
- **Branch:** `main` (single branch per repository, 0 open PRs).
