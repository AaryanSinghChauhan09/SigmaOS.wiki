# Debian-Inspired Edition & Packaging Architecture

> **Last Updated:** 2026-12-19 | **Suite:** `trixie` (`trixie-sigmaos` overlay) | **Parity Audit:** **170/170 passed**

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
| **Archive & `.deb` Core** | `SigmaOS-dpkg`, `SigmaOS-dpkg-deb`, `SigmaOS-dpkg-buildflags`, `SigmaOS-dpkg-buildpackage`, `SigmaOS-dpkg-divert`, `SigmaOS-dpkg-parsechangelog`, `SigmaOS-dpkg-repack`, `SigmaOS-dpkg-scan`, `SigmaOS-dpkg-source`, `SigmaOS-update-alternatives` | Pure-Rust `ar`/`tar`, build flags, diversions, triggers, alternatives, repack, source/changelog |
| **APT & Keyring** | `SigmaOS-apt`, `SigmaOS-apt-cdrom`, `SigmaOS-apt-extracttemplates`, `SigmaOS-apt-file`, `SigmaOS-apt-ftparchive`, `SigmaOS-apt-key`, `SigmaOS-apt-listbugs`, `SigmaOS-apt-listchanges`, `SigmaOS-apt-mark`, `SigmaOS-apt-mint`, `SigmaOS-apt-show-source`, `SigmaOS-apt-transport-https`, `SigmaOS-apt-transport-tor`, `SigmaOS-apt-utils`, `SigmaOS-aptdaemon`, `SigmaOS-aptitude`, `SigmaOS-aptkit`, `SigmaOS-daemon-apt` | `deb822` parsing, `Contents-<arch>`, security-pocket filtering, keyring mgmt, pinning |
| **Overlay & Repo Mgmt** | `SigmaOS-pkgs` (`debian/`), `SigmaOS-reprepro`, `SigmaOS-deb-to-pkg`, `SigmaOS-debc`, `SigmaOS-debdiff`, `SigmaOS-debsums`, `SigmaOS-debtags` | `trixie-sigmaos` `reprepro` distributions, `sigmaos-base` / `sigmaos-desktop-xfce` / `sigmaos-archive-keyring`, checksum & tag verification |
| **Packaging & QA** | `SigmaOS-debhelper`, `SigmaOS-quilt`, `SigmaOS-changelog` | `dh` sequencer, patch-series stack, `render-debian` `dpkg-parsechangelog` output |
| **Bootstrap, Install & Tasks** | `SigmaOS-debootstrap`, `SigmaOS-mmdebstrap`, `SigmaOS-live-installer`, `SigmaOS-live-usb-builder`, `SigmaOS-live-environment`, `SigmaOS-live-iso`, `SigmaOS-live-media`, `SigmaOS-preseed`, `SigmaOS-tasksel`, `SigmaOS-automated-installation` | Offline `--resolve-only`/`--index`, cross-arch rootfs, preseed validation, task `.desc` selection |
| **Init, Boot, Security & System** | `SigmaOS-systemd*` (29 crates), `SigmaOS-udev`, `SigmaOS-udev-rules`, `SigmaOS-udevd`, `SigmaOS-libudev0-shim`, `SigmaOS-grub`, `SigmaOS-grub-configurator`, `SigmaOS-bootloader-installation`, `SigmaOS-bootloader-theme`, `SigmaOS-initramfs`, `SigmaOS-initramfs-tools`, `SigmaOS-dracut`, `SigmaOS-cron`, `SigmaOS-logrotate`, `SigmaOS-man-db`, `SigmaOS-netplan`, `SigmaOS-polkit`, `SigmaOS-lightdm`, `SigmaOS-lightdm-settings`, `SigmaOS-cups-filters` | `#![forbid(unsafe_code)]`, real AAA tests (0 dummy `2+2` tests remaining across APT/dpkg/deb/Mint/Debian/systemd/Cinnamon/Flatpak) |
| **Desktop & Sandboxing** | `SigmaOS-cinnamon*` (7 crates), `SigmaOS-flatpak-*` (4 crates), `SigmaOS-mint*`, `SigmaOS-timeshift`, `SigmaOS-needrestart`, `SigmaOS-doctor`, `SigmaOS-welcome` | Desktop policy, Flatpak `[Context]` `filesystems=` parsing, LUKS1/2 header parsing, firmware matching, snapshots |

## 3. Automated Fleet Parity Gate

Run in [`SigmaOS`](https://github.com/AaryanSinghChauhan09/SigmaOS):

```sh
make verify
make debian-audit
```

`scripts/audit_debian_derivative_parity.py` enforces **170/170** checks: `trixie` pinning, `deb822` + `unattended-upgrades` + `preseed.cfg`, `SigmaOS-pkgs` `trixie-sigmaos` overlay layout, `#![forbid(unsafe_code)]`, `tests/`, `GPL-3.0-or-later`, and zero external-distro origin hints.

## 4. Security, Branch & Rolling-Release Hygiene Audit (2026-12-19)

- **Fleet-Wide Secret Scan (1,676 checkouts, 25,508 files):** `0` real hardcoded secrets/keys/tokens (only 4 test fixtures in `SigmaOS-mac-installer` and `SigmaOS-windows-vm`, including the AWS docs example key `AKIAIOSFODNN7EXAMPLE`).
- **Offline-First Web Suite CDN Audit (7 checked-out repos):** `0` external CDN URLs across `SigmaOS-office-web`, `SigmaOS-office`, `SigmaOS-betteroffice`, `SigmaOS-genoffice`, `SigmaOS-ilovepdf`, `SigmaOS-webapp-manager`, and `SigmaOS-craft`.
- **Swappable Stack & Declarative Upgrades:** Replaced stubs with real working CLIs + AAA tests in `SigmaOS-init` (`systemd`/`openrc`/`runit`/`s6` adapter), `SigmaOS-init-systemd`, `SigmaOS-init-openrc`, `SigmaOS-init-runit`, `SigmaOS-debtap` (cycles/orphans/rdeps), `SigmaOS-kernel-debian` (`trixie`/`linux-image-amd64` + cmdline validator), `SigmaOS-firewall` (default-deny `nftables`/`ufw` policy + port validator), `SigmaOS-btrfs` (subvolume layout/fstab/snapshot validator), and `SigmaOS-checkmate` (path/`os-release` checker); replaced dummy `2+2` tests in `SigmaOS-nixos-configuration`, `SigmaOS-declarative-operating-system-configuration`, `SigmaOS-subiquity`, and `SigmaOS-system-tools`; added AAA tests to `SigmaOS-dbus`, `SigmaOS-betteroffice`, `SigmaOS-genoffice`, `SigmaOS-ilovepdf`, `SigmaOS-webapp-manager`, and `SigmaOS-craft`.
- **Identity Normalization:** Removed external-project docstring phrasing from `SigmaOS-dpkg-divert`, `SigmaOS-dpkg-parsechangelog`, `SigmaOS-debsums`, `SigmaOS-linux-mint`, `SigmaOS-mint`, `SigmaOS-subiquity`, `SigmaOS-dbus`, and `SigmaOS-list-unreleased`.
- **Network, Audio, Bluetooth & Desktop Hardening (21 crates):** Enforced `#![forbid(unsafe_code)]` + SPDX across `SigmaOS-agent-command`, `SigmaOS-bsd-star`, `SigmaOS-file-manager-system`, `SigmaOS-list-unreleased`, `SigmaOS-mangohud`, `SigmaOS-session-manager2`, `SigmaOS-ssh-port-forward-plugin`, `SigmaOS-startup-manager`, `SigmaOS-tools-command-code`, `SigmaOS-dhcp-client`, `SigmaOS-blueman`, and `SigmaOS-alsa-subsystem`; replaced dummy `2+2` tests with real AAA tests across `SigmaOS-chrony`, `SigmaOS-dhcp-client`, `SigmaOS-dhcp-relay`, `SigmaOS-dns-over-tls`, `SigmaOS-dnssec-validation`, `SigmaOS-blueman`, `SigmaOS-bluetooth-manager`, `SigmaOS-bluetoothd`, `SigmaOS-alsa-subsystem`, `SigmaOS-audio-manager`, `SigmaOS-display-manager`, and `SigmaOS-default-application-manager` (fixed XDG `;` list-delimiter bug in `[Default Applications]`).
- **Skills Parity:** All 7 skills in `SigmaOS/skills/` are byte-identical to global agent skills.
- **Branch Audit (1,676 checkouts):** `1,674` on single `main` branch; `2` intentionally preserved unmerged history branches (`SigmaOS-kernel` `local/unpublished-kernel-history`, `SigmaOS-pkgs` `refresh-pgp-keys`).
- **Tag Audit (1,676 checkouts):** Only `SigmaOS-ISO` carries the rolling-release `sigmaos-rolling` tag.
- **License Alignment:** Replaced Apache-2.0 text in `SigmaOS-live-usb-builder/LICENSE` with canonical GNU GPL v3 (`GPL-3.0-or-later`) to match `Cargo.toml` and `COMPONENT.toml` (2026-12-19, per maintainer approval).
