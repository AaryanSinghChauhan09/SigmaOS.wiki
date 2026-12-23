# Debian & Derivatives — Verified Gap Analysis

> **Last Updated:** 2026-12-23 | **Audit Baseline:** `make debian-audit` (`173/173` passing), `SigmaOS/COMPONENTS.toml` (`4,355` entries), `1,954` local `SigmaOS-*` checkouts (`4–7` AI agent skills per repo)

This page records concrete gaps between SigmaOS and **stable Debian (`trixie`)** plus its major derivatives (**Linux Mint / LMDE**, **Ubuntu**, **Pop!_OS**, **Devuan**, **MX Linux**, **Tails**, **Kali**, **Raspberry Pi OS**, **PureOS**, **Parrot**, **Proxmox**), verified directly against the SigmaOS fleet and registry.

---

## 1. Debian Packaging, Archive & QA Toolchain Gaps

| Capability | Debian Standard | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| Clean-room package builder | `sbuild` / `pbuilder` | Missing (`SigmaOS-sbuild`, `SigmaOS-pbuilder` not in registry or local checkouts) | Create `SigmaOS-sbuild` chroot/schroot clean-room `.deb` builder integrated with `SigmaOS-pkgs-deb` |
| Install / upgrade / purge QA | `piuparts` | Missing (`SigmaOS-piuparts` not in registry or local checkouts) | Add `SigmaOS-piuparts` to verify clean install, upgrade, and purge on `trixie` |
| Package-level CI runner | `autopkgtest` (`DEP-8`) | Missing (`SigmaOS-autopkgtest` not in registry or local checkouts) | Add `SigmaOS-autopkgtest` runner executing `debian/tests/control` in QEMU/container sandboxes |
| Source & maintainer scripts | `dpkg-dev`, `devscripts` | `SigmaOS-dpkg-source`, `SigmaOS-dpkg-buildpackage`, `SigmaOS-dpkg-maintscript-helper`, `SigmaOS-dpkg-mergechangelogs`, `SigmaOS-dep3changelog` present; `SigmaOS-dpkg-dev` & `SigmaOS-devscripts` meta-wrappers missing | Consolidate meta-CLI dispatchers or add `SigmaOS-devscripts` parity |
| Archive proxy / local cache | `apt-cacher-ng` | Missing | Add `SigmaOS-apt-cacher-ng` for fast offline/LAN fleet `.deb` builds |
| GPG-signed `.deb` overlay & ISO | Signed `InRelease` + `SHA256SUMS.gpg` | `SigmaOS-pkgs-deb` ships `reprepro` config (`trixie-sigmaos`) + `build-keyring-deb.sh`; unsigned Pages publish | Provision offline/HSM GPG key custody in CI to sign `trixie-sigmaos` and ISO `SHA256SUMS.gpg` |

---

## 2. Boot, Hardware & Multi-Architecture Gaps

| Capability | Debian / Derivative Benchmark | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| UEFI Secure Boot | Debian `shim-signed` + `grub-efi-amd64-signed` | `SigmaOS-ISO` boots UEFI/BIOS in QEMU, but lacks signed `shim` MOK/SB chain | Integrate signed `shim` + kernel signing workflow for installed `trixie` targets |
| Multi-architecture builds | Debian `amd64`, `arm64`, `armhf`, `riscv64`; Raspberry Pi OS `arm64` | `SigmaOS-ISO` Debian live profile targets `amd64` only | Add `arm64` and `riscv64` `mmdebstrap` / `live-build` profiles and QEMU `aarch64` boot-smoke |
| Reproducible ISO gate | Debian `reproducible-builds` (`SOURCE_DATE_EPOCH`) | `SOURCE_DATE_EPOCH` pinned in build scripts | Add double-build SHA-256 comparison gate in CI |
| GPU / Power / Cloud-init | Ubuntu/Pop!_OS (`nvidia-settings`, `system76-power`, `cloud-init`), Mint (`mintdrivers`) | `SigmaOS-dkms`, `SigmaOS-fwupd`, `SigmaOS-mint-drivers` present; `SigmaOS-nvidia-settings`, `SigmaOS-system76-power`, `SigmaOS-cloud-init` missing | Add `SigmaOS-system76-power` (hybrid GPU/power profiles) and `SigmaOS-cloud-init` (VM/cloud provisioning) |

---

## 3. Registered in `COMPONENTS.toml` but Not Checked Out / Implemented Locally

These components already have entries in `SigmaOS/COMPONENTS.toml` (part of the `2,391` registry entries without local checkouts) and should be prioritized for full implementation and local checkout:

- **`SigmaOS-apparmor`** — Mandatory Access Control profiles (Debian/Ubuntu/Mint default MAC).
- **`SigmaOS-mintupdate`** — Level-classified, snapshot-integrated update manager UX (Linux Mint).
- **`SigmaOS-mintinstall`** — Curated `.deb` + Flatpak software catalog frontend (Linux Mint).
- **`SigmaOS-mintsources`** — Mirror-speed selector and `deb822` `.sources` editor (Linux Mint).
- **`SigmaOS-mintbackup`** — User home & package-selection backup/restore tool (Linux Mint).
- **`SigmaOS-lxc`** — Unprivileged system container management (Debian / Proxmox).

---

## 4. Missing Derivative-Inspired Components (Not Yet in Registry)

| Derivative Inspiration | Missing Component(s) | Purpose |
|---|---|---|
| **Debian / Ubuntu / Mint** | `SigmaOS-ufw`, `SigmaOS-unattended-upgrades` | Dedicated `ufw` frontend crate (`nftables` backend) and standalone unattended security-upgrade daemon (`SigmaOS-ISO` currently ships only `50sigmaos-unattended-upgrades` config) |
| **Debian / LMDE / MX** | `SigmaOS-live-build`, `SigmaOS-debian-installer`, `SigmaOS-calamares`, `SigmaOS-mx-tools` | Modularize `SigmaOS-ISO`'s `live-build` + `preseed.cfg` pipeline and add graphical Calamares / MX-style live USB & repair utilities |
| **Tails / Parrot / Kali** | `SigmaOS-firejail`, `SigmaOS-bubblewrap`, `SigmaOS-tor`, `SigmaOS-macchanger` | Userspace application sandboxing (`bwrap`/seccomp), Tor stream isolation, and MAC randomization |
| **Proxmox VE** | `SigmaOS-pve-manager` | Unified KVM + LXC + ZFS/Btrfs cluster & backup management plane |

---

## 5. Post-Install Upgrade & Rollback Loop

- Wire `SigmaOS-timeshift` / `SigmaOS-btrfs` `DPkg::Pre-Invoke` hooks into `SigmaOS-apt` / `SigmaOS-apt-mint` so upgrades automatically take atomic pre-upgrade snapshots (matching Linux Mint / LMDE Timeshift ergonomics).
- Connect `SigmaOS-needrestart` into `apt` `DPkg::Post-Invoke` to flag services and kernels needing restart after security updates.
