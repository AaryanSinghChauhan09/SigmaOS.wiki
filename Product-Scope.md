# SigmaOS — Product Scope

## Decision

**SigmaOS is an Arch Linux-based distribution with an opinionated SigmaOS desktop layer.**

This resolves the scope ambiguity across the repository inventory:

- **Base:** Arch Linux (pacman/libalpm package stack, Arch boot process, Arch package repos as upstream).
- **Differentiator:** the SigmaOS desktop experience — Hyprland-based session, shell, theming, notifications — plus SigmaOS tooling (installer, ISO builder, package-manager frontend).
- **Not:** a from-scratch kernel/OS, a Debian/Mint derivative, or a Windows/macOS application suite.

## What this means concretely

| Layer | Owner | Status |
|---|---|---|
| Kernel, core userspace | Arch Linux upstream | inherited |
| Package database & transactions | pacman/libalpm via `SigmaOS-packages`, `SigmaOS-package-manager` | in progress |
| ISO + installer | `SigmaOS-iso`, `SigmaOS-installer` | installer engine implemented; VM smoke test pending |
| Desktop session | `SigmaOS-desktop`, `SigmaOS-hyprland*`, `SigmaOS-shell*` | integration in progress |
| Apps (Craft/BSD/Office/etc.) | per-component `SigmaOS-*` repos | packaged as Arch packages |

## Support matrix

| Component | Supported | Notes |
|---|---|---|
| x86_64 install (UEFI) | target | GPT, systemd-boot default, GRUB optional |
| LUKS2 full-disk encryption | target | optional at install |
| Btrfs root (@/@home subvols) | target | default; ext4/xfs optional |
| aarch64 | planned | cross-compile path exists in toolchain repos |
| Secure Boot | not yet | planned via sbctl/pre-signed shim |

## Dependency map (high level)

```
SigmaOS-iso ──builds──> sigmaos-desktop-image
SigmaOS-installer ──uses──> pacman/libalpm, systemd-boot
SigmaOS-packages ──wraps──> pacman/libalpm (+ SigPkg format)
SigmaOS-package-manager ──frontend──> SigmaOS-packages
SigmaOS-desktop ──session──> Hyprland + SigmaOS-shell + SigmaOS-* apps
All components ──packaged by──> makepkg/alpm → SigmaOS repo → SigmaOS-iso
```

## Consolidation rule

Components with overlapping responsibility (e.g. multiple `*-kernel` repos, duplicate desktop helpers) are candidates for consolidation into a single canonical repo; the per-component repo-per-component rule applies to *distinct* responsibilities only.
