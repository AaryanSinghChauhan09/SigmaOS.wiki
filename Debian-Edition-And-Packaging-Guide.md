# Debian-Inspired Edition & Packaging Architecture

> **Last Updated:** 2026-12-18 | **Suite:** `trixie` (`trixie-sigmaos` overlay)

SigmaOS adopts Debian's clean separation of mechanism, policy, packaging QA, and reproducible image assembly across both its **Debian Trixie Edition** (`SigmaOS-ISO`) and its modular Rust toolchain (`SigmaOS-*`).

## 1. Debian Trixie Live & Installable Image (`SigmaOS-ISO`)

- **Suite Pinning:** `iso/debian-live/auto/config`, `scripts/build_debian_live.sh`, and `.github/workflows/debian-live-build.yml` pin `trixie` (never floating `stable`).
- **Reproducibility & Provenance:** `build_debian_live.sh` exports `SOURCE_DATE_EPOCH` and emits `out/debian/sigmaos-debian-amd64.manifest.txt` alongside `.iso` and `.sha256`.
- **APT & Security Posture:**
  - `deb822` `.sources` (`/etc/apt/sources.list.d/sigmaos-debian-trixie.sources`) tracking `trixie`, `trixie-updates`, and `trixie-security` with `Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg` (never `apt-key`).
  - `unattended-upgrades` (`50sigmaos-unattended-upgrades`, `20auto-upgrades`) with `Automatic-Reboot "false"`.
  - Ephemeral per-boot live credentials (`sigmaos-live-credentials.service`) held only in volatile `/run`, locked root, SSH password auth disabled, AppArmor, and `ufw`/`nftables` default-deny inbound firewalling.
- **Desktop, Accessibility & Hardware:** `task-xfce-desktop`, PipeWire + WirePlumber, `firmware-*` (including `firmware-sof-signed`), CUPS printing, Bluetooth (`bluez`/`blueman`), `orca` accessibility, `/etc/sigmaos-release`, and `includes.installer/preseed.cfg`.

## 2. `.deb` Overlay & Toolchain Components

| Capability | Canonical Component | Highlights |
|---|---|---|
| **Archive & `.deb` Core** | `SigmaOS-dpkg`, `SigmaOS-dpkg-deb`, `SigmaOS-dpkg-buildflags`, `SigmaOS-dpkg-divert`, `SigmaOS-dpkg-query` | Pure-Rust `ar`/`tar`, build flags, diversions, triggers, alternatives |
| **APT & Keyring** | `SigmaOS-apt`, `SigmaOS-apt-file`, `SigmaOS-apt-key`, `SigmaOS-apt-mark`, `SigmaOS-apt-mint`, `SigmaOS-daemon-apt` | `deb822` parsing, `Contents-<arch>`, security-pocket filtering |
| **Overlay & Repo Mgmt** | `SigmaOS-pkgs` (`debian/`), `SigmaOS-reprepro` | `trixie-sigmaos` `reprepro` distributions, `sigmaos-base` / `sigmaos-desktop-xfce` / `sigmaos-archive-keyring` |
| **Packaging & QA** | `SigmaOS-debhelper`, `SigmaOS-lintian`, `SigmaOS-changelog` | `dh` sequencer, static `.deb` policy checks, `render-debian` `dpkg-parsechangelog` output |
| **Bootstrap, Install & Tasks** | `SigmaOS-mmdebstrap`, `SigmaOS-live-installer`, `SigmaOS-preseed`, `SigmaOS-tasksel` | Cross-arch rootfs, preseed validation, task `.desc` selection |
| **Runtime & Diagnostics** | `SigmaOS-needrestart`, `SigmaOS-doctor`, `SigmaOS-mint-drivers`, `SigmaOS-timeshift` | Deleted-lib/kernel scan, multi-distro diagnostics, firmware matching, snapshots |

## 3. Automated Fleet Parity Gate

Run in [`SigmaOS`](https://github.com/AaryanSinghChauhan09/SigmaOS):

```sh
make verify
make debian-audit
```

`scripts/audit_debian_derivative_parity.py` enforces `trixie` pinning, `deb822` + `unattended-upgrades` + `preseed.cfg`, `SigmaOS-pkgs` `trixie-sigmaos` overlay layout, `#![forbid(unsafe_code)]`, `tests/`, `GPL-3.0-or-later`, and zero external-distro origin hints.
