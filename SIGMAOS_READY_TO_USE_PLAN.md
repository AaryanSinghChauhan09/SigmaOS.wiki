# SigmaOS — Roadmap to a "Ready-to-Use" OS (Linux Mint / Debian class)

**Status:** Planning document  
**Author:** Aaryan Singh Chauhan  
**License:** GPL-3.0-or-later (per AGENTS.md)  
**Constraints:** No `unsafe` Rust code · No hardcoded secrets · GPL-3.0-or-later  
**Target:** x86_64 desktop/laptop (UEFI + BIOS), live ISO + installable system

---

## 1. Executive Summary

SigmaOS currently works as a **proof-of-concept Arch-based live ISO** with a Hyprland desktop and a CLI installer. To become a "ready-to-use" OS like Linux Mint or Debian — something a non-technical user can install, update, and use daily without the terminal — it needs:

| Area | Today | Mint/Debian class |
|------|-------|-------------------|
| Base | Arch rolling (pacman) | Stable, tested, predictable releases |
| Installer | CLI bash script (`sigmaos-install`) | Graphical, guided, partition-aware |
| Desktop | Hyprland (tiling Wayland) only | Familiar stacked layout option + polished defaults |
| Apps | Repo packages, no store | Software center / app manager |
| Updates | `sigmaos-update` (CLI, timer) | GUI update manager with notifications |
| Codecs/drivers | Partial | Multimedia codecs + proprietary GPU/Wi-Fi drivers OOB |
| Localization | None | Many languages, keyboard/timezone in installer |
| Accessibility | Minimal | Orca, high contrast, large text, scalable UI |
| Docs/support | Single download.html link | Handbook, forums, wiki, bug tracker |
| QA/CI | None | Automated image testing, signed releases |

This plan is organized in **four phases** (~12 months to a first stable release), each with deliverables, success criteria, and owners. It assumes SigmaOS stays **Arch-compatible** (reusing `pacman`, Arch packages, and the existing package set) but adds a **SigmaOS stable repository** with pinned, tested packages — the same approach Manjaro/Endeavour use, but with a Mint-style release cadence and GUI tooling.

> **Strategic decision required:** Stay Arch-based (fast, large AUR/Arch package pool, rolling with a stable overlay) or rebase to Debian (true Mint/Debian parity, `apt`, `.deb`, massive stable repo). This plan recommends **staying Arch-based for Phase 1–3** (leverage existing work and the 805-package ISO list you already have), with a documented option to rebase later if Debian parity becomes a hard requirement.

---

## 2. Governance & Compliance (do first, week 1)

- Add a `LICENSE` file (GPL-3.0-or-later) to every repository.
- Add `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` (vulnerability reporting).
- Pin AGENTS.md rules into CI: `cargo build`, `cargo test`, `cargo clippy`, and a grep scan forbidding `unsafe` and hardcoded secrets (tokens/keys/passwords) in committed code.
- Create a canonical home for the OS (git host + issue tracker). Currently there is **no git repo** — this is the #1 blocker for collaboration.
- Adopt semantic versioning for ISO images: `SigmaOS YY.MM` (e.g., `2027.01`).

---

## 3. Phase 1 — Foundation & Stabilization (Months 1–3)

**Goal:** A reproducible, testable, signable build pipeline and a stable package base. No user-facing GUI changes yet.

### 3.1 Source control & build
- [ ] Initialize git repos for: `sigmaos-iso`, `sigmaos-base` (packages/overlay), `sigmaos-installer`, `sigmaos-tools` (Rust system utilities including the DHCP client), `sigmaos-artwork`, `sigmaos-docs`, `sigmaos-website`.
- [ ] Convert the ISO build from a manually-populated `work/iso-work/` directory into declarative build scripts (profile + package list + `airootfs` overlays) so `make iso` / `./build.sh` is fully reproducible from a clean checkout.
- [ ] Add CI (GitHub Actions / Codeberg pipelines) that builds the ISO on every push and on a nightly schedule; publish nightly images to a test channel.
- [ ] Sign ISO images with a SigmaOS release key; publish `sha256sum` + `.sig` files.

### 3.2 Stable package base
- [ ] Create `sigmaos-stable` repository overlay: a curated, pinned set of Arch packages updated on a fixed cadence (e.g., monthly), not continuously.
- [ ] Hold critical packages (`pacman`, `glibc`, `linux`, `systemd`, `sigmaos-base`) via `HoldPkg` (already present in `iso.pacman.conf`) and test upgrades before pushing.
- [ ] Add a `sigmaos-base` meta-package that pulls the default desktop, codecs, drivers, and tools (so `pacman -S sigmaos-base` installs a complete system).

### 3.3 Existing Rust component (DHCP client)
- [ ] Keep `#![forbid(unsafe_code)]`; expand test coverage (lease parsing, expiry, JSON round-trip, malformed input).
- [ ] Move the crate into `sigmaos-tools/` and add it to the ISO package list once packaged.
- [ ] Add man page + CLI help improvements.

### 3.4 Deliverables & exit criteria
- Reproducible ISO builds from git, nightly CI.
- Signed ISO + checksums published.
- `cargo build && cargo test` green on every push.
- One test installation per week documented (pass/fail log).

---

## 4. Phase 2 — Core "Ready to Use" Experience (Months 4–6)

**Goal:** A non-technical user can install SigmaOS from a GUI, get updates and apps without the terminal, and have working multimedia, Wi-Fi, and GPU drivers out of the box.

### 4.1 Graphical installer (`sigmaos-install-gui`)
Replace/augment the CLI `sigmaos-install` with a graphical installer (Python/GTK or Rust/GTK4 or Qt — keep it GPL-compatible and dependency-light):

- [ ] Welcome / language / keyboard selection.
- [ ] Disk detection with safe defaults (use entire disk, or manual partitioning).
- [ ] Btrfs subvolume layout (`@`, `@home`, `@snapshots`, `@var_log`, `@var_tmp`) as in the current CLI installer, plus ext4 option.
- [ ] User creation with password strength check (no empty sudo passwords — current CLI already enforces this).
- [ ] Timezone, locale, hostname.
- [ ] Optional: proprietary driver toggle (NVIDIA), codec toggle, Secure Boot toggle.
- [ ] "Try SigmaOS" (live session) vs "Install SigmaOS".
- [ ] Summary screen + progress + replayable log.
- [ ] Offline-first: works without internet; packages pulled from ISO first, network only for updates.

### 4.2 Software center (`sigmaos-software`)
- [ ] GUI app to browse, search, install, and remove packages (flatpak + pacman backend preferred, so proprietary/closed apps can ship as Flatpaks while core stays GPL).
- [ ] Categories, ratings, screenshots, updates tab.
- [ ] Polkit authentication for installs (no root terminal).

### 4.3 Update manager (`sigmaos-update-gui`)
- [ ] GUI front-end to `sigmaos-update` with notifications when updates are available.
- [ ] Security-only updates distinguished from full updates.
- [ ] "Update now" / "Remind later" / scheduled updates.
- [ ] Pre-update Btrfs snapshot (tie into `sigmaos-snapshot`) + one-click rollback entry in GRUB.

### 4.4 Drivers, codecs & firmware
- [ ] Ship `linux-firmware` (already in list) + `linux-firmware-nvidia/amd/etc`.
- [ ] NVIDIA proprietary driver option in installer + `nvidia-dkms` in stable repo.
- [ ] Multimedia codecs: `ffmpeg`, `gstreamer` plugins (already largely present), patent-encumbered codecs in a clearly-marked "non-free" repo section.
- [ ] GPU driver selection at install: Mesa (default), NVIDIA proprietary, hybrid.

### 4.5 Desktop polish (Hyprland first, add a traditional option later)
- [ ] Default Hyprland config that behaves like a traditional desktop (taskbar via waybar, app menu via rofi, dock-like behavior optional).
- [ ] First-run wizard: `sigmaos-welcome` already exists — expand into a full welcome tour.
- [ ] Theme picker (`sigmaos-theme-picker`) with light/dark + accent colors.
- [ ] Consistent icon theme (Papirus already present), cursor, fonts (JetBrains Mono + Liberation + Noto already present).
- [ ] Power management: `power-profiles-daemon` + laptop lid handling already present; test on laptops.

### 4.6 Deliverables & exit criteria
- Graphical installer tested on bare metal + VM (BIOS + UEFI).
- Software center + update manager usable end-to-end without a terminal.
- Fresh install boots to desktop, Wi-Fi + audio + GPU acceleration work.
- Update + snapshot + rollback cycle verified (upgrade → snapshot → break → rollback → boot).

---

## 5. Phase 3 — Polish, Localization & Accessibility (Months 7–9)

**Goal:** Mint/Debian-level fit-and-finish for a global audience.

### 5.1 Localization (i18n)
- [ ] `locale-gen` for en_US + at least: es, fr, de, pt, it, ja, zh_CN, hi, ar, ru.
- [ ] Installer translated (language picker at start).
- [ ] Desktop + system tools translated (`.po`/`.mo` via gettext).
- [ ] Keyboard layout + timezone picked in installer and applied to installed system.

### 5.2 Accessibility (a11y)
- [ ] Orca screen reader support tested in live session and installed system.
- [ ] High-contrast theme + large-font option in theme picker.
- [ ] Installer navigable with keyboard only (Tab/Enter/arrow), screen-reader announcements.
- [ ] Display scaling / fractional scaling for HiDPI.

### 5.3 Documentation & help
- [ ] User handbook (installation, desktop basics, updates, snapshots, troubleshooting) in Markdown → HTML/PDF.
- [ ] `sigmaos-doctor` already exists — expand checks (Wi-Fi, Bluetooth, suspend/resume, printer) and add "send logs to support" option.
- [ ] Contextual F1 help in installer and software center.
- [ ] `man` pages for CLI tools.

### 5.4 Artwork & branding
- [ ] Logo, wallpaper, Plymouth/GRUB theme, login/session branding ("SigmaOS" consistently).
- [ ] `about` dialog showing version, license, warranty disclaimer.

### 5.5 Deliverables & exit criteria
- OS usable in ≥5 languages end-to-end.
- Accessibility checklist passed (keyboard-only install, Orca smoke test).
- Handbook published; `sigmaos-doctor` covers top-10 support issues.

---

## 6. Phase 4 — Release, Infrastructure & Community (Months 10–12)

**Goal:** A public, supportable release with update infrastructure.

### 6.1 Release model
- [ ] Stable release every 6 months (e.g., `2027.06`, `2027.12`), supported ~12 months.
- [ ] Optional LTS release every 2 years (like Mint/LMDE).
- [ ] Rolling "edge" channel for testers; stable channel for daily users.

### 6.2 Package mirrors & updates
- [ ] SigmaOS package repository mirror network (geo-mirrored like Arch).
- [ ] Mirror status page; `choose-mirror` (already present) improved to rank by speed.
- [ ] Delta updates / `pacman` hooks to keep snapshot policy sane.

### 6.3 Website & support
- [ ] Website: download page (ISO + checksums + signature), handbook, release notes.
- [ ] Issue tracker + discussion forum / matrix channel.
- [ ] Bug report template integrated with `sigmaos-doctor` log collection.

### 6.4 Hardware certification
- [ ] Certified hardware list (laptops/desktops tested for install + suspend + Wi-Fi + GPU).
- [ ] Community hardware reports (opt-in telemetry: no personal data, GPL-compliant).

### 6.5 Deliverables & exit criteria
- First stable ISO (`SigmaOS 1.0`) publicly downloadable with signed checksums.
- Repository mirrors syncing; update channel live.
- Handbook + forum live; ≥3 community contributors.

---

## 7. Ongoing — Quality, Security & Maintenance

- [ ] **CI:** ISO boot test in QEMU on every PR; `cargo test` + clippy on Rust code; shellcheck on installer/tools.
- [ ] **Security:** `sigmaos-secureboot` (sbctl MOK) documented and tested; signed packages; CVE monitoring for pinned packages.
- [ ] **Snapshot/rollback:** `sigmaos-snapshot` pacman hooks already exist — test pre/post upgrade snapshots automatically in CI.
- [ ] **No secrets:** automated pre-commit scan for API keys/tokens; rotate any found immediately.
- [ ] **License audit:** every shipped package/tool compatible with GPL-3.0-or-later; proprietary bits (NVIDIA driver, codecs) clearly separated and opt-in.

---

## 8. Risks & Mitigation

| Risk | Mitigation |
|------|------------|
| Arch base moves faster than SigmaOS can test | Use the `sigmaos-stable` overlay with monthly pinned updates; test upgrades in CI before pushing. |
| GUI installer development slows the timeline | Keep CLI `sigmaos-install` as fallback; ship GUI installer as optional in first stable, mandatory by 1.1. |
| Small team / single maintainer | Phase scope tightly; accept community contributions early; document "good first issues." |
| Proprietary driver/copyright concerns | Keep codecs/drivers in a separate non-free repo section; opt-in only; clear license notices. |
| Rolling-rebase breakage | Btrfs snapshots + GRUB rollback entries on every update (already architected via `sigmaos-snapshot`). |

---

## 9. Suggested First 30 Days (immediate backlog)

1. Create git repos + move current `sigmaos-repos/SigmaOS-ISO` contents into `sigmaos-iso`.
2. Add `LICENSE` (GPL-3.0-or-later), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`.
3. CI workflow: `cargo build`, `cargo test`, shellcheck, secret scan.
4. Declarative ISO build script so `build.sh` works from a clean checkout.
5. Nightly signed ISO + checksum publishing.
6. One documented bare-metal install per week using the current CLI installer; log failures.

---

## 10. How to measure "ready to use"

A user should be able to:
1. Download the ISO, verify the signature, write it to USB.
2. Boot live, test Wi-Fi/audio/desktop without installing.
3. Run the graphical installer, answer ~7 questions, and have a working system in ~15–20 minutes.
4. Boot into a desktop with a browser, file manager, text editor, and software center.
5. Get update notifications, apply them via GUI, and roll back via a GRUB entry if something breaks.
6. Read the handbook in their language and get community support when stuck.

If all six are true for a non-technical user, SigmaOS is ready to use.

---

*This plan aligns with AGENTS.md: GPL-3.0-or-later, no `unsafe` code, no hardcoded secrets. Adjust timelines based on team size; a single maintainer should expect 12–18 months to a solid 1.0, a small team 6–12 months.*

---

## Update — 2026-12-20: Debian track now exists

The strategic decision in §1 is partially superseded: SigmaOS now ships a
**Debian trixie edition** alongside the Arch flagship — live-build image,
d-i preseed installer, `sigmaos-debian-rolling` release, and a
`SigmaOS-pkgs-deb` reprepro overlay (`trixie-sigmaos`) in preparation.
See `SIGMAOS_DEBIAN_GAP_PLAN.md` §13 for verified state and remaining
gates. The Arch-based phases below still apply to the flagship track;
the Debian edition follows `SIGMAOS_DEBIAN_GAP_PLAN.md` phases instead.
