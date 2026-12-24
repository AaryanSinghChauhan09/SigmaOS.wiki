# What Prevents SigmaOS From Running (Diagnosis & Fixes)

> **Last Verified:** 2026-12-24 | **Scope:** Host build environment, QEMU live/installer execution, bare-metal boot, and post-install package runtime

SigmaOS **does boot and pass automated QEMU smoke & installer tests in CI** (`Debian trixie live image`, `Build SigmaOS ISO`, `debian-installer-e2e`), and local ISOs exist at `SigmaOS-ISO/out/debian/sigmaos-debian-amd64.hybrid.iso` and `iso-test/sigmaos-desktop*.iso` with `/dev/kvm` available. However, several concrete blockers prevent SigmaOS from building natively on all hosts, booting on all bare-metal machines, or running the full `SigmaOS-*` component fleet inside the live/installed OS.

---

## 1. Host Build Blockers (Building ISOs Locally)

| Blocker | Observed Evidence | How to Fix |
|---|---|---|
| **Arch `mkarchiso` missing on Debian/Mint hosts** | `command -v mkarchiso` fails on Linux Mint 27 host | Run `SigmaOS-ISO/scripts/build_archiso.sh` inside an `archlinux:latest` container (`--privileged`) instead of directly on Debian/Mint |
| **Host `live-build` legacy `d-i` bug** | Host `/usr/lib/live/build/lb_binary_debian-installer` references `linux-image-2.6-amd64`, forcing `build_debian_live.sh` to fall back to `--debian-installer none` | Build inside `debian:trixie-slim` container (matching `.github/workflows/debian-live-build.yml`) so `debian-installer` (`live`) is included |

---

## 2. Bare-Metal Boot & Hardware Blockers

| Blocker | Observed Evidence | How to Fix |
|---|---|---|
| **UEFI Secure Boot requires manual cert enrollment** | Arch `*-secureboot.iso` uses a custom `SigmaOS-SecureBoot-CA.crt` requiring per-machine MOK/firmware `db` enrollment; standard ISOs are unsigned | Enrol `SigmaOS-SecureBoot-CA.crt` in firmware/MOK for Arch ISOs, or build Debian ISOs in `debian:trixie-slim` with `shim-signed` + `grub-efi-amd64-signed` |
| **`arm64` & `riscv64` bare-metal** | `build_archiso.sh` targets `x86_64` only; `build_debian_live.sh` now supports `SIGMAOS_DEBIAN_ARCH=amd64\|arm64` (`riscv64` still missing) | Wire `arm64` QEMU boot-smoke into CI and add `riscv64` profile |
| **No out-of-tree GPU / proprietary DKMS pre-seeded** | `sigmaos.list.chroot` includes generic `firmware-*` packages, not proprietary NVIDIA/DKMS driver bundles | Wire `SigmaOS-mint-drivers` / `SigmaOS-dkms` post-install hardware detection into first-boot setup |

---

## 3. Post-Install Package & Fleet Runtime Blockers

| Blocker | Observed Evidence | How to Fix |
|---|---|---|
| **Signed `.deb` overlay disabled by default** | `build_debian_live.sh` only embeds `sigmaos-overlay.sources` + `sigmaos-archive-keyring.gpg` when `SIGMAOS_DEB_REPO_URL` and `SIGMAOS_ARCHIVE_KEYRING` are set; `debian-live-build.yml` only signs `*.iso.sig` when `SIGMAOS_GPG_KEY_FILE` is set | Provision CI GPG key custody (`SIGMAOS_GPG_KEY_FILE`) and set `SIGMAOS_DEB_REPO_URL` + `SIGMAOS_ARCHIVE_KEYRING` by default in `debian-live-build.yml` |
| **Fleet crates not yet packaged into ISOs** | `1,958` `SigmaOS-*` repos exist in the workspace, while `sigmaos.list.chroot` installs `74` Debian base/XFCE packages and only a subset of SigmaOS tools are packaged in `SigmaOS-pkgs` / `SigmaOS-pkgs-deb` | Batch-package `SigmaOS-*` Rust binaries via `SigmaOS-pkgs-deb` (`reprepro` `trixie-sigmaos`) + `SigmaOS-sbuild`, verify with `SigmaOS-piuparts`/`SigmaOS-autopkgtest`, and add metapackages to `sigmaos.list.chroot` |
| **Unchecked-out registry entries** | `2,385` of `4,349` `COMPONENTS.toml` entries have no local checkout (including `SigmaOS-apparmor`, `SigmaOS-mintupdate`, `SigmaOS-mintinstall`, `SigmaOS-mintsources`, `SigmaOS-mintbackup`, `SigmaOS-lxc`) | Check out / implement priority Mint & Debian components locally and wire them into `SigmaOS-pkgs-deb` |

---

## 4. Running SigmaOS Locally Right Now (QEMU)

To boot the already-built Debian `trixie` ISO locally with KVM acceleration:
```sh
qemu-system-x86_64 -enable-kvm -m 4096 -smp 2 \
  -cdrom SigmaOS-ISO/out/debian/sigmaos-debian-amd64.hybrid.iso \
  -boot d -vga virtio -display gtk
```
Or run the Arch desktop ISO (`iso-test/sigmaos-desktop.iso`) in the same way.
