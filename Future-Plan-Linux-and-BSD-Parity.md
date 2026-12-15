# Future Plan: Linux & BSD Distro Parity and Swappable Stack

> **Repo Creation & Quota Note (2026-12-09):** `gh` CLI is not authenticated in the current environment and GitHub repository creation quota has been constrained at 1,693+ public repositories. Per SigmaOS policy, missing standalone components are documented in this consolidated Linux & BSD future plan and implemented/consolidated inside existing canonical fleet repositories until `gh auth` / creation quota is available.

## 1. Verified Fleet & Recent Debian Parity Deliveries
- **Registry Snapshot (`make verify` 2026-12-09):** `COMPONENTS.toml` declares **4,067** entries; **1,818** `SigmaOS-*` sibling directories (**1,663** local git checkouts); **150** consolidated suite constituents (0 missing from registry, 0 self-references, 0 multi-suite conflicts); `make verify` **29 pass / 2 expected warns / 0 fail**.
- **`SigmaOS-debconf`** (`c6814fc`): Ported `debconf-apt-progress` (debconf 1.5.x) onto the frontend/ConfModule stack — `#![forbid(unsafe_code)]`, 0 clippy warnings, **67/67** differential scenarios byte-identical vs real tool, and 8 AAA integration tests passing.
- **`SigmaOS-dpkg-buildtree`**: Ported `dpkg-buildtree` (dpkg 1.22.6) to Rust — `#![forbid(unsafe_code)]`, 0 clippy warnings, **41/41** differential scenarios byte-identical vs real tool, and 8 AAA integration tests passing.
- **`SigmaOS-dpkg-buildflags`**: Ported `dpkg-buildflags` (dpkg 1.22.6) to Rust — `#![forbid(unsafe_code)]`, 0 clippy warnings, **102/102** differential scenarios byte-identical vs real tool, and 11 AAA integration tests passing.
- **`SigmaOS-dpkg-mergechangelogs`**: Ported `dpkg-mergechangelogs` (dpkg 1.22.6) to Rust — `#![forbid(unsafe_code)]`, 0 clippy warnings, **103/103** differential scenarios identical vs real tool, and 17 AAA integration tests passing.
- **`SigmaOS-lintian`** (`da76e8b`): Added `lintian-overrides` support (`OverrideRule`, `parse_overrides`, `apply_overrides`, auto-loading `debian/source/lintian-overrides`, `--override-file`, `--show-overrides`) and `.dsc`/`.changes` policy checks (`lint_dsc`, `lint_changes`) — `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 21 passing tests (19 lib + 2 AAA CLI integration tests).
- **`SigmaOS-equivs`** (`38e30c3`): Added executable (`0o755`) Debian maintainer script embedding (`preinst`, `postinst`, `prerm`, `postrm`) via `build_tar_with_modes`/`build_deb_with_scripts` and `Multi-Arch` validation (`no`, `same`, `foreign`, `allowed`) — `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 10 passing tests (8 unit + 2 AAA CLI integration tests).
- **`SigmaOS-apt-cacher`** (`c384129`): Implemented `CacheStore` with path-traversal-safe `safe_path`, `lookup`, atomic `store` (fail-fast `AcError::Offline` when `offline_mode = true` or `--offline`), `import_dir`, `export_dir`, and CLI commands (`cache-get`, `import`, `export`, `--offline`) — `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 12 passing tests (9 unit + 3 AAA CLI integration tests).
- **`SigmaOS-debtags`** (`7c62e41`): Implemented patch/vendor overlay application (`TagPatchOp`, `parse_tag_patch`, `apply_patch`, `--patch=FILE`, `apply-patch`), tag hierarchy rollups (`rollup_counts`, `debtags rollup [PREFIX]`), `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 16 passing tests (12 unit + 4 AAA CLI integration tests).
- **`SigmaOS-debclean`** (`f09095a`): Expanded `xclean` parity (top-level `.pc/`, `*.orig`, `*.rej`, `debian/*.upload`, `debian/autoreconf.{before,after}`), added quilt `.pc/applied-patches` safety guard (`--force` required if patches applied), added `--dry-run --json` output, `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 13 passing tests (9 unit + 4 AAA CLI integration tests).
- **`SigmaOS-dpkg-scansources`** (`a65e879`): Added `-a`/`-A`/`--arch` architecture filtering, `[override-file [path-prefix]]` injection (`Priority`, `Section`, `Maintainer`), `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 10 passing tests (6 unit + 4 AAA CLI integration tests).
- **`SigmaOS-dpkg-scanpackages`** (`81f1065`): Implemented override-file field injection (`Priority`, `Section`, `Maintainer` including `old => new`), `-a`/`-A`/`--arch` filtering (`<arch>` and `all`), `-m`/`--multiversion`, and `[path-prefix]` — `#![forbid(unsafe_code)]`, 0 clippy warnings, `fmt` clean, and 12 passing tests (8 unit + 4 AAA CLI integration tests).
- **`SigmaOS-mmdebstrap`** (`3d2fad2`): Registered in `COMPONENTS.toml` (`2329b81`) as `in-progress` for Debian-compatible rootfs bootstrapping — added RAII `InstallRollbackGuard` for interrupted installs, cross-architecture QEMU user-mode emulator staging (`amd64`, `arm64`, `armhf`, `armel`, `i386`, `riscv64`, `ppc64el`, `s390x`), `#![forbid(unsafe_code)]`, 0 clippy warnings, and 17 passing tests (13 unit + 4 AAA CLI integration tests).
- **`SigmaOS-apt-sortpkgs`** (`fa8de1c`): Completed `hammerhead-title` parity audit — `#![forbid(unsafe_code)]`, 0 clippy warnings, 42/42 differential cases byte-identical against `/usr/bin/apt-sortpkgs` (apt 2.8.4), and 6 AAA integration tests passing.
- **`SigmaOS-deb-systemd-invoke`** (`8f899a8`): Enforced `#![forbid(unsafe_code)]`, 0 clippy warnings, 12/12 AAA CLI tests passing.
- **`SigmaOS-debian-distro-info`** (`f5b3d24`): Enforced `#![forbid(unsafe_code)]`, 0 clippy warnings, 6/6 AAA CLI tests passing.

## 2. Swappable Stack Architecture
SigmaOS separates mechanism from policy via `COMPONENT.toml` contracts and `tools-sigmaos.sh` interconnects so every layer is swappable:
- **Kernel**: Arch stock, LTS, Hardened, or BSD-track kernels (`SigmaOS-kernel`, `SigmaOS-kernel-rhel`, `SigmaOS-kernel-rocky`).
- **Init System**: `systemd`, OpenRC, `runit`, `s6` (`SigmaOS-systemd`, `SigmaOS-deb-systemd-helper`, `SigmaOS-deb-systemd-invoke`).
- **Display Server & DE/WM**: Wayland (Hyprland, Sway, River), X11, Deskland (`SigmaOS-desktop`, `SigmaOS-deskland`).
- **Package Authority**: `pacman` / `sigmaos-pm`, NixOS-style declarative generations (`SigmaOS-declarative-operating-system-configuration`), and multi-distro fallback (`apt`, `dpkg`, `dnf`, `zypper`).
- **Bootloader & Recovery**: GRUB, `systemd-boot`, Limine, Btrfs snapshot rollback (`sigmaos-snapshot`, `SigmaOS-fallback-boot`, `SigmaOS-timeshift`).

## 3. Debian-Based Distro Parity & Missing Component Mapping
Audit against Debian, Ubuntu, and Linux Mint core tooling (2026-12-09):
- **Already Present (21):** `dpkg-repack`, `dselect`, `equivs`, `gdebi`, `lintian`, `tasksel`, `update-alternatives`, `mintinstall`, `mintupdate`, `mintstick`, `timeshift`, `snapd`, `flatpak`, `appstream`, `fwupd`, `needrestart`, `checkinstall`, `reprepro`, `apparmor`, `dpkg-statoverride`, `dpkg-trigger`.
- **Missing / Consolidated Targets (35):**
  - *Package & Archive Tooling* -> consolidate into `SigmaOS-dpkg` / `SigmaOS-apt-utils` / `SigmaOS-apt`: `dpkg-query`, `dpkg-deb`, `dpkg-split`, `dpkg-sig`, `apt-listdifferences`, `apt-mirror`, `apt-offline`, `apt-src`, `apt-xapian-index`, `debmirror`, `aptly`, `dput`, `debsums`, `alien`.
  - *Build & QA Sandboxes* -> consolidate into `SigmaOS-debhelper` / `SigmaOS-sandbox`: `pbuilder`, `piuparts`, `sbuild`.
  - *Boot, Init & System Bridges* -> consolidate into `SigmaOS-bootloader` / `SigmaOS-systemd` / `SigmaOS-update-system`: `update-grub`, `update-initramfs`, `update-rc.d`, `invoke-rc.d`, `unattended-upgrades`, `do-release-upgrade`, `ubuntu-drivers`, `command-not-found`, `popularity-contest`.
  - *GUI, Network, Firewall & Installers* -> consolidate into `SigmaOS-software-manager` / `SigmaOS-firewall` / `SigmaOS-ISO`: `synaptic`, `galternatives`, `software-properties`, `netplan`, `ufw`, `live-build`, `calamares`, `cdebconf`, `debian-installer`.

## 4. Multi-Distro Parity & Fallback Roadmap
| Target Distro | Parity & Fallback Focus | Existing / Planned Component |
| :--- | :--- | :--- |
| **Arch & Omarchy** | Live ISO, `.theme` engine, fuzzy launcher, update/overlay parity | `SigmaOS-ISO`, `SigmaOS-omarchy-menu`, `SigmaOS-theme-set` |
| **NixOS** | Declarative system config & generation rollback | `SigmaOS-declarative-operating-system-configuration`, `SigmaOS-nixos-configuration` |
| **Debian / Mint / Ubuntu** | `apt`/`dpkg` compat, PAM/nsswitch/sysctl parity, fallback boot | `SigmaOS-apt`, `SigmaOS-apt-sortpkgs`, `SigmaOS-debian-compat`, `SigmaOS-fallback-boot` |
| **openSUSE Slowroll** | `zypper` + `transactional-update` atomic snapshot bridge | Planned: `SigmaOS-slowroll-compat` (staged after quota reset) |
| **RHEL / Rocky Linux** | `dnf`/RPM spec parity, SELinux policy profiles | `SigmaOS-dnf`, `SigmaOS-kernel-rhel`, `SigmaOS-kernel-rocky` |

## 5. BSD Family Roadmap
Building on existing `SigmaOS-bsd-*` components (`free`, `open`, `dragonfly`, `ghost`, `hardened`, `midnight`, `nomad`, `ports`):
- **FreeBSD / GhostBSD / NomadBSD**: ZFS boot environments (`bectl`-style integration with `sigmaos-snapshot`) and `pkg` wrapper parity.
- **OpenBSD / HardenedBSD**: `pledge`/`unveil`-inspired sandbox profiles (`SigmaOS-sandbox`) and `doas` privilege escalation parity.
- **DragonFlyBSD / MidnightBSD**: HAMMER2 snapshot concepts and `mports` metadata bridge.

## 6. Logging & Error-Tracking Plan
- Standardize structured logging (`env_logger` / JSON-lines under `$XDG_STATE_HOME/sigmaos/logs/`) across all Rust and Bash components.
- Surface fleet-wide diagnostics via `SigmaOS-doctor` and `make verify` (`registry-audit`, `consolidation-audit`, `lint`, `doctor`).
