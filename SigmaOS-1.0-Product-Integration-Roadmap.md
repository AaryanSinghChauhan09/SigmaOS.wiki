# SigmaOS 1.0 Product Integration & 90-Day Readiness Roadmap

> **Last Updated:** 2026-12-25 | **Focus:** Product integration, physical-hardware certification, fleet consolidation, and shippable Arch + Debian releases

SigmaOS already has broad subsystem coverage across its repository fleet. The highest-leverage milestone is **not** creating more standalone scaffolds—it is **one complete, reproducible, upgradeable, hardware-tested image for each supported track** (Arch flagship + Debian `trixie` edition).

---

## 1. Evidence & Maturity Distinction (Required in All Docs & Skills)

Every component page, `STATUS.md`, and `COMPONENTS.toml` review must distinguish between six concrete readiness levels rather than treating registry presence or library code as shipped OS support:

1. **Implemented library API** (`cargo test` passes unit tests)
2. **Working standalone tool** (CLI `--help`/`--dry-run`/`--json` & integration tests pass)
3. **Packaged and shipped** (`.pkg.tar.zst` in `SigmaOS-pkgs` or `.deb` in `SigmaOS-pkgs-deb` `trixie-sigmaos`)
4. **Enabled by default** (present in `SigmaOS-ISO` `packages.x86_64` or `sigmaos.list.chroot` + systemd unit enabled)
5. **Supported by maintainers** (active CI, changelog, deprecation/upgrade policy)
6. **Tested on physical hardware** (logged on real bare-metal hardware beyond QEMU)

---

## 2. Highest-Priority Missing Integration Work

1. **Complete One Stable Desktop Track:** Ship a frozen-package Release Candidate per track (Arch/Hyprland and Debian `trixie`/XFCE); mark experimental DE/WM combinations clearly as preview.
2. **End-to-End Physical Hardware Certification:** Maintain a public physical-hardware compatibility matrix covering suspend/resume, LUKS/TPM unlock, NVIDIA/AMD/Intel graphics, Wi-Fi, Bluetooth, webcams, printers/scanners, Thunderbolt, and `fwupd` firmware updates.
3. **Unified Installer & Recovery:** Unify Arch installer, Debian `d-i` preseed, LUKS + TPM recovery, BIOS GRUB + UEFI `systemd-boot`, dual-boot safety, interruption recovery, and Btrfs/Timeshift snapshot rollback into one predictable flow.
4. **Package-System Coherence:** Define clear layer boundaries (`pacman`/`repo.sigmaos` on Arch, `apt`/`trixie-sigmaos` on Debian, Flatpak for sandboxed desktop apps), enforce signed metadata, and consolidate duplicate package/update/monitor repositories (`SigmaOS-packages`, `SigmaOS-pacman`, `SigmaOS-apt`, `SigmaOS-flatpak-manager2`).
5. **Daily-Desktop & Control Center Parity:** Wire unified settings UX for network, display/multi-monitor/DPI, sound (PipeWire), power profiles, Bluetooth, printers/scanners, localization, accessibility, and backup/restore.
6. **Debian Release Infrastructure:** Complete GPG key custody for `trixie-sigmaos` `InRelease` + `SHA256SUMS.gpg`, `lintian`/`piuparts`/`autopkgtest` CI gates, and point-release upgrade tests (`13.x` → `13.y`).
7. **Fleet Coherence & Consolidation:** Deprecate or merge overlapping scaffolds (`CONSOLIDATION.toml`) so active components have retained CI, packaging, tests, and release ownership.

---

## 3. Best 90-Day Direction

1. Publish an explicit **SigmaOS 1.0 Support Contract** (supported vs. experimental matrix).
2. Freeze one Arch desktop package set and one Debian `trixie` package set.
3. Certify 10–20 representative physical devices (laptops/desktops/ARM64 targets).
4. Make one transactional installer + snapshot + update + recovery pipeline official.
5. Add reproducible-release and upgrade-path CI gates on every ISO change.
6. Deprecate components that do not run in the shipped ISO.
7. Consolidate overlapping registry entries before adding new repositories.
