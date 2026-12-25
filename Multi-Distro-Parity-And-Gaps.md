# Multi-Distro Parity & Gap Analysis (Arch, Bodhi, CachyOS, Debian, elementary, Fedora, Gentoo, Kali, Mint, Pop!_OS, Qubes, GNU/gitGNU)

> **Last Updated:** 2026-12-25 | **Scope:** Cross-distro & GNU toolchain engineering benchmarks & actionable AI-agent gaps across SigmaOS

This page consolidates parity benchmarks and remaining gaps for **Arch**, **CachyOS**, **elementary OS**, **Fedora**, **Gentoo**, **Kali Linux**, **Qubes OS**, and **GNU (`gitGNU`)**, alongside our dedicated guides for [Debian & Derivatives](Debian-And-Derivatives-Gap-Analysis), [Pop!_OS](Pop-OS-Parity-And-Gaps), and [Bodhi Linux](Bodhi-Linux-Parity-And-Gaps).

---

## 1. Cross-Distro Benchmark Matrix

| Distro Inspiration | Key Engineering Strengths | Existing SigmaOS Components | Verified Gaps / Next Steps for AI Agents |
|---|---|---|---|
| **Arch Linux** | Rolling `pacman`/`libalpm`, `repo.sigmaos`, `mkinitcpio`/UKI, clean `archiso` live/installer | `SigmaOS-ISO`, `SigmaOS-pacman`, `SigmaOS-repo`, `SigmaOS-mkinitcpio`, `SigmaOS-arch-install-scripts` | Expand `repo.sigmaos` signed binary coverage and hardware GPU/Wi-Fi bare-metal QA |
| **CachyOS** | BORE/EEVDF scheduler tuning, `x86-64-v3`/`v4` + LTO optimization, `ananicy-cpp`, fast mirror ranking | `SigmaOS-linux-cachy` (`local=True`), `SigmaOS-ananicy-cpp`, `SigmaOS-reflector` | Add `x86-64-v3` build-profile flags in `SigmaOS-pkgs`/`SigmaOS-sbuild`, check out `SigmaOS-cachyos`, and document scheduler sysctl tuning |
| **elementary OS** | Pantheon HIG consistency, Gala Wayland/X11 compositor, Flatpak-first curated AppCenter | `SigmaOS-pantheon` (`local=True`), `SigmaOS-flatpak-*` | Check out/implement `SigmaOS-elementaryos` & `SigmaOS-pantheon-panel` locally; enforce consistent HIG & Flatpak portal permissions |
| **Fedora** | `dnf5` transactions, Silverblue `rpm-ostree` atomic image updates, SELinux enforcing, `systemd-zram-generator` | `SigmaOS-dnf`, `SigmaOS-rpm-ostree`, `SigmaOS-kernel-fedora`, `SigmaOS-linux-fedora`, `SigmaOS-archlinux-selinux` | Check out `SigmaOS-ostree` locally, unify `sigmaos-pm` `dnf` integration tests, and enable `zram` defaults in `SigmaOS-ISO` |
| **Gentoo** | Portage `USE`-flag feature matrix, hybrid source/`binhost` builds, `eselect` provider switching | `SigmaOS-portage`, `SigmaOS-emerge`, `SigmaOS-kernel-gentoo`, `SigmaOS-linux-gentoo` (`local=True`) | Wire declarative `USE`-style feature profiles into `SigmaOS-declarative-operating-system-configuration` & `SWAP.toml` |
| **Kali Linux** | Debian-based security/forensic live mode (read-only/no-automount disks), `kali-tweaks`, isolated security/audit metapackages | `SigmaOS-linux-kali`, `SigmaOS-nmap`, `SigmaOS-sec-audit`, `SigmaOS-security-audit`, `SigmaOS-auditd` (`local=True`) | Check out `SigmaOS-wireshark` locally; add forensic live no-automount boot profile in `SigmaOS-ISO`; `SigmaOS-macchanger` now covers MAC randomization/restore (implemented locally; GitHub repo pending rate-limit cooldown) — remaining: `SigmaOS-kali` metapackage wiring |
| **Qubes OS** | Compartment isolation (`sys-net`, `sys-firewall`, `sys-usb`, disposable VMs), `qrexec` policy RPC, split-GPG/SSH | `SigmaOS-linux-qubes` (`local=True`), `SigmaOS-container-runtime`, `SigmaOS-wasm` | Model disposable sandboxed app-VMs / MicroVMs in `SigmaOS-linux-qubes` & `SigmaOS-container-runtime` with strict `qrexec`-style policy allowlists |
| **GNU (`gitGNU`)** | POSIX/GNU `coreutils`, `binutils`, `gcc`, `glibc`, `gdb`, `make`, `autotools`, `bash`, `grep`, `sed`, `gettext`, `guix` reproducible builds | `SigmaOS-binutils`, `SigmaOS-cut`, `SigmaOS-expand`, `SigmaOS-fmt`, `SigmaOS-groups`, `SigmaOS-pinky`, `SigmaOS-printf`, `SigmaOS-seq`, `SigmaOS-stdbuf`, `SigmaOS-unexpand`, `SigmaOS-who` (`local=True`) | Check out & implement registry-only toolchain/coreutils (`SigmaOS-gcc`, `SigmaOS-glibc-compat`, `SigmaOS-gdb-multiarch`, `SigmaOS-make`, `SigmaOS-autoconf`, `SigmaOS-gnu-as`, `SigmaOS-gnu-ld`, `SigmaOS-gnu-diff-utilities`, `SigmaOS-gnu-find-utilities`, `SigmaOS-gnu-gettext`, `SigmaOS-bash`, `SigmaOS-grep`, `SigmaOS-sed`) with differential CLI tests |
| **Debian, Mint, Pop!_OS, Bodhi** | `trixie` + `deb822` + `signed-by=`, `sbuild`/`piuparts`/`autopkgtest`, `timeshift`/`mintupdate`, `system76-power`/`kernelstub`, `Moksha`/low-RAM | `SigmaOS-ISO` (`amd64`+`arm64`), `SigmaOS-dpkg*`, `SigmaOS-apt*`, `SigmaOS-sbuild`, `SigmaOS-piuparts`, `SigmaOS-autopkgtest`, `SigmaOS-apparmor`, `SigmaOS-ufw`, `SigmaOS-unattended-upgrades`, `SigmaOS-mint*` | See [Debian-And-Derivatives-Gap-Analysis](Debian-And-Derivatives-Gap-Analysis), [Pop-OS-Parity-And-Gaps](Pop-OS-Parity-And-Gaps), and [Bodhi-Linux-Parity-And-Gaps](Bodhi-Linux-Parity-And-Gaps) |

---

## 2. Priority Cross-Distro Tasks for AI Agents

1. **Atomic & Swappable Stack (`Fedora` + `Gentoo` + `NixOS`):** Keep `SWAP.toml` + `SigmaOS-rpm-ostree`/`SigmaOS-portage` contracts aligned with `--dry-run` rollback previews.
2. **Performance & Scheduler Profiles (`CachyOS` + `Bodhi`):** Provide opt-in `x86-64-v3`/BORE/sysctl and `zram` low-RAM profiles without breaking baseline `x86_64`/`amd64` compatibility.
3. **Compartment & MAC Isolation (`Qubes` + `Kali` + `Debian` + `Fedora`):** Combine `SigmaOS-apparmor` + `SigmaOS-ufw` + `SigmaOS-linux-qubes` disposable sandbox policies with Kali-style read-only forensic boot and authorized-scope auditing (`SigmaOS-sec-audit`, `SigmaOS-nmap`).
4. **Cohesive Desktop & App Store UX (`elementary` + `Mint` + `Pop!_OS`):** Standardize Flatpak portals, `deb822` sources (`SigmaOS-mintsources`), update levels (`SigmaOS-mintupdate`), and HiDPI scaling across sessions.
5. **GNU Toolchain & Coreutils Parity (`gitGNU`):** Implement registry-only `SigmaOS-make`, `SigmaOS-autoconf`, `SigmaOS-gcc`, `SigmaOS-gdb-multiarch`, `SigmaOS-gnu-*`, `SigmaOS-grep`, and `SigmaOS-sed` with byte-identical exit codes, streaming I/O, `#![forbid(unsafe_code)]`, and zero upstream leaks.
