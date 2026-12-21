# Debian Edition Parity Checklist

> **Last Updated:** 2026-12-20 | **Scope:** live image vs installed system vs Arch flagship | **Component:** `SigmaOS-ISO`

Every row is ✅ shipped, 🔶 partial/documented-difference, or ⬜ gap. Differences are intentional where noted; silent divergence is a bug.

## Base system

| Capability | Live (ISO) | Installed | Arch flagship | Status |
|---|---|---|---|---|
| Kernel | Debian trixie `linux-image` (signed chain) | same | Arch `linux` | ✅ documented difference |
| Init | systemd | systemd | systemd | ✅ |
| Package manager | apt + `sigmaos-base` overlay | apt + `trixie-sigmaos` overlay | pacman | ✅ documented difference |
| Sources | trixie + trixie-updates + trixie-security (+sigmaos suites when `SIGMAOS_DEB_REPO_URL` set) | same via `sigmaos-debian-trixie.sources`/`sigmaos-overlay.sources` | Arch repos | ✅ |
| Unattended security updates | `unattended-upgrades` + `needrestart`, auto-reboot off | same | `sigmaos-update` | ✅ |
| SigmaOS tools | `sigmaos-doctor` + `sigmaos-welcome` + live-credentials service in image; `sigmaos-changelog` via `sigmaos-base` overlay once published | same | fleet components | 🔶 image parity done; changelog pending overlay publish |

## Desktop & session

| Capability | Live | Installed | Arch flagship | Status |
|---|---|---|---|---|
| Session | XFCE/X11 | XFCE/X11 (tasksel + preseed) | Hyprland/Wayland | 🔶 intentional stability split (Phase 5 decision) |
| Wayland session | — | — | Hyprland | ⬜ optional later (labwc/sway) |
| Panel/launcher | xfce4-panel | same | waybar + Quickshell | ✅ |
| Theming | SigmaOS defaults | same | Wallust presets | 🔶 |

## Apps out of the box

| App | Status |
|---|---|
| Firefox ESR | ✅ in package list |
| LibreOffice | ✅ `task-xfce-desktop` set |
| VLC / GStreamer | ✅; `plugins-bad` behind non-free toggle with licence note |
| CUPS printing | ✅ + doctor queue check |
| Bluetooth (bluez + blueman) | ✅ |
| Accessibility (orca, at-spi2-core) | ✅ in list; installer keyboard-nav ⬜ |
| Installer languages | 🔶 en_US only today; ≥5 target |

## Hardware & drivers

| Capability | Status |
|---|---|
| Firmware set (`firmware-*`, `firmware-sof-signed`) | ✅ |
| Wi-Fi (NetworkManager + iwd path) | ✅ doctor reports link state |
| Suspend/lid | 🔶 doctor probes `/sys/power/mem`; bare-metal validation pending |
| NVIDIA opt-in | ⬜ detection-only planned (non-free, no auto-install) |
| arm64 / other arches | ⬜ amd64 only, declared on download page |

## Install & upgrade

| Capability | Status |
|---|---|
| Live USB → install | 🔶 d-i preseed path (Path B); Calamares Path A spike pending |
| Unattended install | ✅ d-i preseed e2e green (run `50739144257`): zero prompts through GRUB install + reboot; installed-system boot verified |
| UEFI + BIOS | 🔶 iso-hybrid; QEMU smoke in CI |
| LUKS | 🔶 manual via partman-crypto prompts; not default |
| Point-release upgrade | 🔶 CI upgrade-path test pending first point release |
| Codename migration (trixie→forky) | ⬜ documented reinstall/migration window |
| Snapshot rollback | ⬜ none — documented honestly (no snapper on Debian) |

## Release engineering & trust

| Capability | Status |
|---|---|
| Signed ISO (detached GPG) | 🔶 CI job staged; needs `SIGMAOS_GPG_KEY_FILE` secret |
| Signed SHA256SUMS / release page | 🔶 `sigmaos-debian-rolling` release live (parts + sha256 + manifest); GPG signature pending key custody |
| Reproducible builds | 🔶 dispatch-only double-build SHA-256 gate; `SOURCE_DATE_EPOCH` + squashfs timestamp clamping merged, validation run in progress |
| `trixie-sigmaos` signed repo | 🔶 reprepro tooling + keyring deb ready; first publish pending |
| lintian / autopkgtest gates | ✅ pkgs-deb + sigmaos-changelog |
| piuparts install/upgrade | ⬜ needs published point-release debs |
| Public CVE→package tracker | ⬜ Phase 4.3 follow-up |

## See Also

- [Debian-Edition-And-Packaging-Guide](Debian-Edition-And-Packaging-Guide.md)
- [Coming-From-Debian](Coming-From-Debian.md)
- [Fleet-Status](Fleet-Status.md)
