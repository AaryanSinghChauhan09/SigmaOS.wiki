# Coming from Debian to SigmaOS (Debian Trixie Edition)

> **Last Updated:** 2026-12-23 | **Audience:** Debian trixie users evaluating or migrating to SigmaOS Debian Edition | **Component:** `SigmaOS-ISO` (`iso/debian-live/`)

SigmaOS Debian Edition is a Debian trixie derivative: it uses the stock Debian kernel, `apt`, `systemd`, and the Debian archive — plus a SigmaOS overlay (`trixie-sigmaos`) of SigmaOS-native tools and an XFCE desktop session. It is **not** a Debian rebase of the Arch flagship; the two editions share components but differ in session defaults.

## What stays the same

- Debian trixie package archive, `trixie`, `trixie-updates`, `trixie-security` sources
- `unattended-upgrades` + `needrestart` + `apt-listchanges` security hygiene
- `deb822` `.sources` format, `Signed-By` keyrings (never `apt-key`)
- XFCE desktop, PipeWire + WirePlumber, Firefox ESR, LibreOffice, VLC
- No `HoldPkg`/`IgnorePkg` pinning of Debian packages — you always track the archive

## What changes

| Area | Debian | SigmaOS Debian Edition |
|---|---|---|
| Default session | XFCE/X11 (same) | XFCE/X11 — session parity is intentional; the Wayland flagship is the Arch edition |
| SigmaOS tools | — | `sigmaos-base` metapackage: `sigmaos-doctor`, `sigmaos-changelog`, `sigmaos-welcome`, `sigmaos-live-credentials`, update hygiene |
| Extra apt source | — | `sigmaos-overlay.sources` → `trixie-sigmaos` + `trixie-sigmaos-security` suites (only when the ISO is built with `SIGMAOS_DEB_REPO_URL`) |
| Installer | Debian Installer / Calamares | `debian-installer` live image with `includes.installer/preseed.cfg` (guided LVM defaults) |
| Live session credentials | `user`/password you set | ephemeral per-boot credential via `sigmaos-live-credentials.service`; never persisted |
| Point releases | Debian `13.x` cadence | SigmaOS point release within ~2 weeks of each Debian point release; upgrade path tested in CI |

## Install paths

1. **Live USB → install:** boot the hybrid ISO, run the installer from the live session. The preseed answers locale/keyboard/partitioning defaults; the user password is prompted for — live credentials are never copied to disk.
2. **Unattended:** the same `preseed.cfg` drives a fully unattended install except the user-password prompt.

## Upgrading

- **Point releases:** `apt update && apt dist-upgrade` tracks `trixie`/`trixie-updates`/`trixie-security` plus the SigmaOS suites; security updates arrive via `unattended-upgrades` (auto-reboot off).
- **Codename migration:** when Debian moves trixie → forky, SigmaOS follows the same freeze/migration window; see the wiki `Debian-Edition-And-Packaging-Guide` for the pinning model. There is no `do-release-upgrade` equivalent yet — plan for a reinstall or wait for the documented migration path.
- **Honest limits:** Debian has no snapshot/rollback hook on this edition; `apt` downgrades are not a supported rollback story.

## Known differences & gaps

- The `trixie-sigmaos` overlay **is published** (unsigned dev publish on GitHub Pages: `https://aaryansinghchauhan09.github.io/SigmaOS-pkgs-deb/`); `sigmaos-base` and suite debs install on first boot via `sigmaos-debian-extras.service`. Signed publishes are pending maintainer GPG key custody — see `SigmaOS-pkgs-deb/wiki/pkgs-deb_Wiki.md`.
- Wayland session is not the default on this edition (stability choice); see the parity checklist in `Debian-Trixie-Parity`.
- arm64 and other architectures are not supported yet — amd64 only.

## See Also

- [Debian-Edition-And-Packaging-Guide](Debian-Edition-And-Packaging-Guide.md)
- [Debian-Trixie-Parity](Debian-Trixie-Parity.md)
- [Installer-Guide](Installer-Guide.md)
- [Security-and-Encryption](Security-and-Encryption.md)
- [Fleet-Status](Fleet-Status.md)
