# Debian & Derivatives — Verified Gap Analysis

> **Last Updated:** 2026-12-26 | **Audit Baseline:** `audit_debian_derivative_parity.py` (**`206/206` passing, `0` failed**; `SigmaOS-ISO/scripts/build_debian_live.sh --validate-only` passing on `amd64` & `arm64`), `SigmaOS/COMPONENTS.toml` (`4,375` entries), checked-out Rust `SigmaOS-*` crates passing `cargo test --offline` (`4–7` AI agent skills per repo). See also: [What-Prevents-SigmaOS-From-Running](What-Prevents-SigmaOS-From-Running).

This page records concrete gaps between SigmaOS and **stable Debian (`trixie`)** plus its major derivatives (**Linux Mint / LMDE**, **Ubuntu**, **Pop!_OS**, **Devuan**, **MX Linux**, **Tails**, **Kali**, **Raspberry Pi OS**, **PureOS**, **Parrot**, **Proxmox**), verified directly against the SigmaOS fleet and registry. See [Pop-OS-Parity-And-Gaps](Pop-OS-Parity-And-Gaps) for dedicated Pop!_OS workstation/laptop details (`COSMIC`, `system76-power`, `kernelstub`, `popsicle`, `repoman`, recovery refresh).

---

## 1. Debian Packaging, Archive & QA Toolchain Gaps

| Capability | Debian Standard | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| Clean-room package builder | `sbuild` / `pbuilder` | **Implemented & Pushed (`SigmaOS-sbuild`)**: suite pinning, `.dsc` RFC822 parser (`Checksums-Sha256` + traversal guards), `.buildinfo`/`.changes` synthesis, `SOURCE_DATE_EPOCH`, `unshare`/`schroot` planner (`7/7` AAA tests pass) | Add `SigmaOS-pbuilder` alias if needed |
| Install / upgrade / purge QA | `piuparts` | **Implemented & Pushed (`SigmaOS-piuparts`)**: rootfs snapshot diffing (leftover/modified/removed/broken-symlink), `dpkg/status` & conffile purge audit, `--plan` lifecycle & `--check-status` CLI (`8/8` AAA tests pass); wired in `SigmaOS-pkgs-deb` (`8cad5fd`) | Maintain in `trixie-sigmaos` CI |
| Package-level CI runner | `autopkgtest` (`DEP-8`) | **Implemented & Published (`SigmaOS-autopkgtest`)**: RFC822 `debian/tests/control` parser (`Tests-Directory`, `Features`, `Classes`), `flaky`/`skippable` (exit 77) handling, `AUTOPKGTEST_TMP`/`AUTOPKGTEST_ARTIFACTS` execution, DEP-8 exit codes `0/2/4/8` (`5/5` tests pass); CLI smoke wired in `SigmaOS-pkgs-deb` (`8cad5fd`) | Expand per-package `debian/tests/control` suites |
| Policy & `.deb` lint checker | `lintian`, `adequate` | **Implemented & Published (`SigmaOS-lintian`)** (`19` unit + `3` integration tests pass; `--help`, `--version`, `--pedantic`, `--json`, overrides; `[PASS] compliant`) + `SigmaOS-piuparts` (`8/8` tests); `lintian` gate wired in `SigmaOS-pkgs-deb` `ci.yml` & `publish-repo.yml` (`8cad5fd`) | Keep zero-error overlay policy |
| Archive & QA CLI parity | `apt-listbugs`, `apt-listchanges`, `debtags`, `apt-ftparchive`, `apt-utils`, `aptitude`, `apt-file`, `apt-cache`, `apt`, `needrestart`, `debhelper`, `devscripts`, `reprepro` | **Upgraded & Pushed (`2026-12-26`)**: `--json`, `--dry-run`, `--version`/`-V`, `apt-listbugs` & `apt-listchanges` APT `Pre-Install-Pkgs` v2/v3 hook pipelines (`--apt`, `-y`/`-n`/`-q`/`-D`, `--which`, `--since`, `--show-all`), `apt-utils sortpkgs`, `needrestart -b/--batch`, `debtags show/related/grep/check`, `apt-ftparchive` Release overrides, `apt-cache` unused-dep cleanup, and `SigmaOS-binutils` extraction traversal guard | Expand online BTS/mirror sync hooks |
| Offline-first zero-CDN web suites & live boot | `SigmaOS-betteroffice`, `SigmaOS-genoffice`, `SigmaOS-webapp-manager`, `SigmaOS-ISO` | **Upgraded & Pushed (`2026-12-26`)**: embedded zero-CDN PWAs (`export-pwa` + local `serve`), site-isolation profiles + `.desktop` export, and `scripts/run_debian_live.sh` KVM launcher verified (`SIGMAOS_LIVE_CREDENTIAL_READY` + `1280x800` XFCE session) | Keep ISO & overlay synced on point releases |
| Archive management & bug reporting | `dak`, `reportbug` | Covered via `SigmaOS-reprepro` (`34/34` tests) + `SigmaOS-pkgs-deb` (`smoke-debs.sh`: `10 .deb(s)` green) + `SigmaOS-doctor` (`smoke.sh` green) | Maintain lintian-clean archive ingestion and GPG-signed `InRelease` |
| Source & maintainer scripts | `dpkg-dev`, `devscripts` | **Implemented & Published (`SigmaOS-dpkg-dev` `6/6` tests; `SigmaOS-devscripts` `6/6` tests)** alongside `SigmaOS-dpkg-source`, `SigmaOS-dpkg-buildpackage`, `SigmaOS-dpkg-maintscript-helper`, `SigmaOS-dpkg-mergechangelogs`, `SigmaOS-dep3changelog` | Wire `debuild` QA gate into `SigmaOS-ISO` / `SigmaOS-pkgs-deb` |
| Archive proxy / local cache | `apt-cacher-ng` | **Implemented & Upgraded (`SigmaOS-apt-cacher-ng`, `8595935`)**: pull-through HTTP cache with ETag/Last-Modified revalidation, Remap + AllowedHosts, HTTP `Range` (`206`/`416`), `sweep` expiry (`--dry-run`/`--json`), and `/_stats` + `/acng-report.html` endpoints (`20/20` tests green); `SIGMAOS_APT_PROXY` (`--apt-http-proxy`) wired in `SigmaOS-ISO/scripts/build_debian_live.sh` (`31790c0`) | Wire into `SigmaOS-pkgs-deb` container builds |
| GPG-signed `.deb` overlay & ISO | Signed `InRelease` + `SHA256SUMS.gpg` | `SigmaOS-pkgs-deb` ships `reprepro` config (`trixie-sigmaos`) + `build-keyring-deb.sh`; unsigned Pages publish | Provision offline/HSM GPG key custody in CI to sign `trixie-sigmaos` and ISO `SHA256SUMS.gpg` |

---

## 2. Boot, Hardware & Multi-Architecture Gaps

| Capability | Debian / Derivative Benchmark | Current SigmaOS State | Gap / Recommended Action |
|---|---|---|---|
| UEFI Secure Boot | Debian `shim-signed` + `grub-efi-amd64-signed` | `SigmaOS-ISO` boots UEFI/BIOS in QEMU, but lacks signed `shim` MOK/SB chain | Integrate signed `shim` + kernel signing workflow for installed `trixie` targets |
| Multi-architecture builds | Debian `amd64`, `arm64`, `armhf`, `riscv64`; Raspberry Pi OS `arm64` | `SigmaOS-ISO/scripts/build_debian_live.sh` (`747ef47`) validates `SIGMAOS_DEBIAN_ARCH=amd64\|arm64\|armhf\|riscv64` against pinned `trixie` (`74` packages) | Add QEMU `aarch64`/`riscv64` boot-smoke in CI |
| Reproducible ISO gate | Debian `reproducible-builds` (`SOURCE_DATE_EPOCH`) | `SOURCE_DATE_EPOCH` pinned in build scripts | Add double-build SHA-256 comparison gate in CI |
| GPU / Power / Cloud-init | Ubuntu/Pop!_OS (`nvidia-settings`, `system76-power`, `cloud-init`), Mint (`mintdrivers`) | `SigmaOS-dkms`, `SigmaOS-fwupd`, `SigmaOS-mint-drivers`, **`SigmaOS-system76-power` (`22/22` tests, published)**, **`SigmaOS-cloud-init` (`33/33` tests, published)**, **`SigmaOS-nvidia-settings` (`3/3` tests, implemented locally)** | Wire into `SigmaOS-ISO` cloud/laptop profiles and publish `SigmaOS-nvidia-settings` after rate-limit cooldown |

---

## 3. Registered in `COMPONENTS.toml` — Implemented & Published

Previously registry-only entries now implemented and published to GitHub with full `.md` docs, 4 AI agent skills, `#![forbid(unsafe_code)]`, and passing AAA test suites:

- **`SigmaOS-mintinstall`** (`5/5` tests, published) — Curated `.deb` + Flatpak software catalog frontend (Linux Mint).
- **`SigmaOS-lxc`** (`4/4` tests, published) — Unprivileged system container management (Debian / Proxmox).

*(Note: **`SigmaOS-apparmor`**, **`SigmaOS-mintbackup`** (`17` tests), **`SigmaOS-mintsources`** (`21` tests), **`SigmaOS-unattended-upgrades`** (`35` tests, published to GitHub), and **`SigmaOS-mintupdate`** (`14` tests) are also implemented with full `.md` docs, 4–7 AI agent skills, and passing AAA test suites.)*

---

## 4. Missing Derivative-Inspired Components (Not Yet in Registry)

| Derivative Inspiration | Missing Component(s) | Purpose |
|---|---|---|
| **Debian / Ubuntu / Mint** | ~~`SigmaOS-unattended-upgrades`~~ — **implemented & upgraded (`a93934d`)** (`36/36` tests; origin allow-lists, floating-codename guard, `MinimalSteps` phased install, `Mail`/`MailOnlyOnError`, `AptHistorySource`, `systemd` service/timer & `cron` units, JSONL journal) | `SigmaOS-ufw` is implemented locally with `nftables` compiler & `2/2` AAA tests |
| **Debian / LMDE / MX** | **`SigmaOS-live-build` (`4/4` tests, `deb822` + security pocket + `armhf` + `SOURCE_DATE_EPOCH` guard, published)**, **`SigmaOS-debian-installer` (`3/3` tests, published)**, **`SigmaOS-calamares` (`2/2` tests, local)**, **`SigmaOS-mx-tools` (`2/2` tests, local)** | Remaining: wire into `SigmaOS-ISO` CI and publish `SigmaOS-calamares` + `SigmaOS-mx-tools` after `createRepository` rate-limit cooldown |
| **Tails / Parrot / Kali** | **`SigmaOS-firejail` (`17/17` tests, `b274081`)**, **`SigmaOS-tor` (`16/16` tests, `d953895`, `ControlPort` `SIGNAL NEWNYM` + `circuit-status`)**, **`SigmaOS-macchanger` (`16/16` tests)**, and **`SigmaOS-bubblewrap` (`28/28` tests)** all **implemented & published**; `SigmaOS-ISO` (`5c5460f`) ships `85-sigmaos-forensic-noautomount.rules` + `sigmaos-forensic-mode` | Remaining: live `tor` daemon runtime integration in ISO |
| **Proxmox VE** | **`SigmaOS-pve-manager` (`10/10` tests, `eb4e442`, `StorageKind::Btrfs` + `cluster_quorum` evaluation)**, **`SigmaOS-lxc` (`5/5` tests, `a72ec74`, `userns-exec` + `lxc-usernsexec` argv builder)** | Remaining: live multi-node QEMU/ZFS/Btrfs daemon wiring |

---

## 5. Post-Install Upgrade & Rollback Loop (Filled in `SigmaOS-ISO`)

- `SigmaOS-ISO/iso/debian-live/config/includes.chroot/etc/apt/apt.conf.d/80sigmaos-timeshift-snapshot` wires `DPkg::Pre-Invoke` to create non-fatal `timeshift` pre-upgrade snapshots on configured installed systems.
- `SigmaOS-ISO/iso/debian-live/config/includes.chroot/etc/apt/apt.conf.d/90sigmaos-needrestart` wires `DPkg::Post-Invoke` to list services/kernels needing restart after upgrades on installed targets.
- `SigmaOS-ISO/iso/debian-live/config/package-lists/sigmaos.list.chroot` includes `shim-signed`, `grub-efi-amd64-signed`, and `timeshift`.

### Mint-Parity CLI Upgrades

- `SigmaOS-apt-mint` (`0cca608`): Added `--version`/`-V`, `--json` output across `updates`, `security`, `sources`, `policy`, `holds`, `hold`, `unhold`, and `refresh-check`, and `--dry-run` simulation for `hold`/`unhold`, verified by unit + CLI integration tests.
- `SigmaOS-mint-drivers` (`dfe943e`): Added `--version`/`-V` and `--dry-run` support for `plan` (text and `--json`), verified by unit + CLI integration tests.
- `SigmaOS-mintupdate`, `SigmaOS-mintsources`, `SigmaOS-mintbackup`, `SigmaOS-mintstick`, `SigmaOS-mintlocale`: Verified clean across `cargo test --offline`, `cargo clippy --all-targets --all-features -- -D warnings`, and `cargo fmt --all -- --check`.
