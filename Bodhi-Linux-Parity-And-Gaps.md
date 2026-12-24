# Bodhi Linux Parity & Gap Analysis

> **Last Updated:** 2026-12-24 | **Scope:** SigmaOS vs. Bodhi Linux (Debian/Ubuntu-based minimalist, ultra-low-RAM desktop engineering benchmarks)

This page tracks engineering lessons and gaps between SigmaOS and **Bodhi Linux**, complementing [Debian-And-Derivatives-Gap-Analysis](Debian-And-Derivatives-Gap-Analysis), [Pop-OS-Parity-And-Gaps](Pop-OS-Parity-And-Gaps), and [Competitor-Parity-And-Gap-Matrix](Competitor-Parity-And-Gap-Matrix).

---

## 1. Bodhi Linux Benchmark vs. SigmaOS Current State

| Bodhi Linux Component / Feature | Purpose | Current SigmaOS State | Gap / Next Step for AI Agents |
|---|---|---|---|
| **Moksha Desktop (`EFL`)** | Lightweight, modular Enlightenment-derived desktop running smoothly in ~300–512 MiB RAM | `SigmaOS-enlightenment` in `COMPONENTS.toml` (`local=False`); Debian ISO ships XFCE (`task-xfce-desktop`), Arch ISO ships Hyprland | Check out and implement `SigmaOS-enlightenment` / lightweight `SigmaOS-moksha` compositor & module manager (`--dry-run` config validation, AAA tests) |
| **Minimalist Base Image Philosophy** | Ship only essential core + terminal + browser + package manager; no bloatware | `SigmaOS-ISO/iso/debian-live/config/package-lists/sigmaos.list.chroot` (`74` packages, ~2.5 GiB hybrid ISO) | Add an optional `sigmaos-minimal` live-build profile (`< 1.2 GiB` ISO, `< 512 MiB` boot RAM) for low-spec & VM workloads |
| **Terminology / Lightweight EFL Apps** | GPU/software-accelerated lightweight terminal & minimal file/image tools (`ephoto`, `epour`) | `foot` (Arch Wayland) and `xfce4-terminal` (Debian XFCE) | Document lightweight fallback terminal/editor bindings in `SigmaOS-desktop` & `SigmaOS-system-tools` |
| **AppPack / `bodhi-appcenter`** | Curated lightweight `.deb` bundles & offline-friendly app showcase | `SigmaOS-mintinstall` (registry only), `SigmaOS-pkgs-deb` (`trixie-sigmaos` overlay) | Add a curated `sigmaos-minimal-desktop` metapackage in `SigmaOS-pkgs-deb` |
| **Legacy / Low-Spec Hardware Support** | Fast boot on older BIOS/UEFI laptops with limited RAM/CPU | `SigmaOS-ISO` requires 4 GiB RAM (`README.md` recommends 8 GiB) | Profile zram (`systemd-zram-generator`) + lightweight session defaults in `SigmaOS-ISO` to support 1–2 GiB RAM targets |

---

## 2. Priority Actions for AI Agents

1. **Lightweight Desktop Profile (`SigmaOS-enlightenment`):** Check out locally, implement modular desktop/shelf/module config validation with `#![forbid(unsafe_code)]`, `--dry-run`, `--json`, and AAA tests.
2. **Low-RAM `zram` & Minimal ISO Profile (`SigmaOS-ISO`):** Add `zram-tools` / `systemd-zram-generator` defaults and a minimal `sigmaos-debian-lite` package list option for low-memory hardware and fast QEMU CI runs.
3. **Curated Minimal Metapackage (`SigmaOS-pkgs-deb`):** Add a lightweight metapackage alongside `sigmaos-meta` for minimal workstation/VM installs.
