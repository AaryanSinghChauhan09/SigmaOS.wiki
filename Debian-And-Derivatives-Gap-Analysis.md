# Debian & Derivatives — Verified Gap Analysis

> **Last Updated:** 2026-12-24 | **Audit Baseline:** `make debian-audit` (`177/177` passing), `SigmaOS/COMPONENTS.toml` (`4,349` entries), `1,958` `SigmaOS-*` repos (`4–7` AI agent skills per repo). See also: [What-Prevents-SigmaOS-From-Running](What-Prevents-SigmaOS-From-Running).

This page records concrete gaps between SigmaOS and **stable Debian (`trixie`)** plus its major derivatives (**Linux Mint / LMDE**, **Ubuntu**, **Pop!_OS**, **Devuan**, **MX Linux**, **Tails**, **Kali**, **Raspberry Pi OS**, **PureOS**, **Parrot**, **Proxmox**), verified directly against the SigmaOS fleet and registry. See [Pop-OS-Parity-And-Gaps](Pop-OS-Parity-And-Gaps) for dedicated Pop!_OS workstation/laptop details (`COSMIC`, `system76-power`, `kernelstub`, `popsicle`, `repoman`, recovery refresh).

---

## 1. Debian Packaging, Archive & QA Toolchain Gaps

| Capability | Debian Standard | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| Clean-room package builder | `sbuild` / `pbuilder` | **Implemented & Pushed (`SigmaOS-sbuild`)**: suite pinning, `.dsc` safety, `SOURCE_DATE_EPOCH`, `unshare`/`schroot` planner (`3/3` AAA tests pass) | Add `SigmaOS-pbuilder` alias if needed |
| Install / upgrade / purge QA | `piuparts` | **Implemented & Pushed (`SigmaOS-piuparts`)**: rootfs snapshot diffing, leftover/modified/broken-symlink detection (`2/2` AAA tests pass) | Wire into `SigmaOS-pkgs-deb` CI |
| Package-level CI runner | `autopkgtest` (`DEP-8`) | **Implemented & Pushed (`SigmaOS-autopkgtest`)**: RFC822 `debian/tests/control` parser, restriction/arch evaluator, DEP-8 exit codes (`2/2` AAA tests pass) | Wire into `SigmaOS-ISO` CI |
| Source & maintainer scripts | `dpkg-dev`, `devscripts` | `SigmaOS-dpkg-source`, `SigmaOS-dpkg-buildpackage`, `SigmaOS-dpkg-maintscript-helper`, `SigmaOS-dpkg-mergechangelogs`, `SigmaOS-dep3changelog` present; `SigmaOS-dpkg-dev` & `SigmaOS-devscripts` meta-wrappers missing | Consolidate meta-CLI dispatchers or add `SigmaOS-devscripts` parity |
| Archive proxy / local cache | `apt-cacher-ng` | **Implemented locally (`SigmaOS-apt-cacher-ng`)**: pull-through HTTP cache with ETag/Last-Modified revalidation, Remap + AllowedHosts, atomic `.acngmeta` sidecars (`17` tests green; GitHub repo pending rate-limit cooldown) | Range/206 responses, expiry sweeper, stats endpoint; wire into `SigmaOS-ISO`/`SigmaOS-pkgs-deb` builds |
| GPG-signed `.deb` overlay & ISO | Signed `InRelease` + `SHA256SUMS.gpg` | `SigmaOS-pkgs-deb` ships `reprepro` config (`trixie-sigmaos`) + `build-keyring-deb.sh`; unsigned Pages publish | Provision offline/HSM GPG key custody in CI to sign `trixie-sigmaos` and ISO `SHA256SUMS.gpg` |

---

## 2. Boot, Hardware & Multi-Architecture Gaps

| Capability | Debian / Derivative Benchmark | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| UEFI Secure Boot | Debian `shim-signed` + `grub-efi-amd64-signed` | `SigmaOS-ISO` boots UEFI/BIOS in QEMU, but lacks signed `shim` MOK/SB chain | Integrate signed `shim` + kernel signing workflow for installed `trixie` targets |
| Multi-architecture builds | Debian `amd64`, `arm64`, `armhf`, `riscv64`; Raspberry Pi OS `arm64` | `SigmaOS-ISO/scripts/build_debian_live.sh` now supports `SIGMAOS_DEBIAN_ARCH=amd64\|arm64` | Add `riscv64` profile and QEMU `aarch64` boot-smoke in CI |
| Reproducible ISO gate | Debian `reproducible-builds` (`SOURCE_DATE_EPOCH`) | `SOURCE_DATE_EPOCH` pinned in build scripts | Add double-build SHA-256 comparison gate in CI |
| GPU / Power / Cloud-init | Ubuntu/Pop!_OS (`nvidia-settings`, `system76-power`, `cloud-init`), Mint (`mintdrivers`) | `SigmaOS-dkms`, `SigmaOS-fwupd`, `SigmaOS-mint-drivers` present; `SigmaOS-nvidia-settings`, `SigmaOS-system76-power`, `SigmaOS-cloud-init` missing | Add `SigmaOS-system76-power` (hybrid GPU/power profiles) and `SigmaOS-cloud-init` (VM/cloud provisioning) |

---

## 3. Registered in `COMPONENTS.toml` but Not Checked Out / Implemented Locally

These components already have entries in `SigmaOS/COMPONENTS.toml` (part of the `2,391` registry entries without local checkouts) and should be prioritized for full implementation and local checkout:

- **`SigmaOS-mintinstall`** — Curated `.deb` + Flatpak software catalog frontend (Linux Mint).
- **`SigmaOS-lxc`** — Unprivileged system container management (Debian / Proxmox).

*(Note: **`SigmaOS-apparmor`**, **`SigmaOS-mintbackup`** (`17` tests), **`SigmaOS-mintsources`** (`21` tests), **`SigmaOS-unattended-upgrades`** (`35` tests, published to GitHub), and **`SigmaOS-mintupdate`** (`14` tests) are now implemented with full `.md` docs, 4–7 AI agent skills, and passing AAA test suites.)*

---

## 4. Missing Derivative-Inspired Components (Not Yet in Registry)

| Derivative Inspiration | Missing Component(s) | Purpose |
|---|---|---|
| **Debian / Ubuntu / Mint** | ~~`SigmaOS-unattended-upgrades`~~ — **implemented & published** (`35` tests; origin allow-lists, floating-codename guard, phased apt-get, JSONL journal) | Remaining: systemd/cron timer unit, mail-on-error reporting, phased upgrades (`MinimalSteps`), apt-history candidate feed (`SigmaOS-ufw` is implemented locally with `nftables` compiler & `2/2` AAA tests) |
| **Debian / LMDE / MX** | `SigmaOS-live-build`, `SigmaOS-debian-installer`, `SigmaOS-calamares`, `SigmaOS-mx-tools` | Modularize `SigmaOS-ISO`'s `live-build` + `preseed.cfg` pipeline and add graphical Calamares / MX-style live USB & repair utilities |
| **Tails / Parrot / Kali** | `SigmaOS-firejail` implemented locally (profile parser → `sigmaos-bwrap` plans, seccomp/Landlock enforcement is its next milestone); `SigmaOS-tor`, `SigmaOS-macchanger`, `SigmaOS-bubblewrap` implemented locally — GitHub repos pending rate-limit cooldown | Userspace application sandboxing (seccomp profiles), Tor stream isolation, and MAC randomization — `SigmaOS-bubblewrap` covers the namespace/mount sandbox layer and `SigmaOS-firejail` the profile/egress-policy layer |
| **Proxmox VE** | `SigmaOS-pve-manager` | Unified KVM + LXC + ZFS/Btrfs cluster & backup management plane |

---

## 5. Post-Install Upgrade & Rollback Loop (Filled in `SigmaOS-ISO`)

- `SigmaOS-ISO/iso/debian-live/config/includes.chroot/etc/apt/apt.conf.d/80sigmaos-timeshift-snapshot` wires `DPkg::Pre-Invoke` to create non-fatal `timeshift` pre-upgrade snapshots on configured installed systems.
- `SigmaOS-ISO/iso/debian-live/config/includes.chroot/etc/apt/apt.conf.d/90sigmaos-needrestart` wires `DPkg::Post-Invoke` to list services/kernels needing restart after upgrades on installed targets.
- `SigmaOS-ISO/iso/debian-live/config/package-lists/sigmaos.list.chroot` includes `shim-signed`, `grub-efi-amd64-signed`, and `timeshift`.
