# SigmaOS → Arch-Based Distros Gap-Closing Plan

**Objective:** Close the gap between `AaryanSinghChauhan09/SigmaOS` and other
Arch-based Linux distributions (EndeavourOS, Manjaro, Garuda, ArcoLinux,
CachyOS, Omarchy, Artix, etc.) so SigmaOS is a competitive, first-class
Arch derivative.

**Scope:** What successful Arch derivatives do that SigmaOS does not yet —
packaging model, installer, desktop UX, update UX, documentation, community —
not parity with upstream Arch itself (covered by
`SIGMAOS_ARCH_GAP_PLAN.md` / `SIGMAOS_ARCH_GAP_PLAN_NEW.md`) and not Omarchy
theming parity (covered by `SIGMAOS_OMARCHY_GAP_PLAN.md`).

**Compliance (AGENTS.md):** GPL-3.0-or-later · No `unsafe` Rust · No
hardcoded secrets · `cargo build`, `cargo test`, `cargo clippy -- -D warnings`,
`cargo fmt --check` clean · Single `main` branch; feature branches only for
work needing tests, merged after tests pass · Docs live in the GitHub Wiki;
`docs/` minimal staging content · SOLID, DRY, KISS, YAGNI; fail-fast errors;
secure defaults · Component manifest: `COMPONENT.toml`.

---

## 1. What Arch derivatives have that SigmaOS lacks

| Area | EndeavourOS | Manjaro | Garuda/Arco/CachyOS | Omarchy | SigmaOS today |
|------|-------------|---------|---------------------|---------|---------------|
| Package base | Near-Arch + overlay | Curated branches (stable/testing/unstable) | Arch + heavy theming/patches | Arch + Hyprland dotfiles | Arch mirrors + local HoldPkg pins |
| Binary repo | `endeavouros` repo | `core`/`extra`/`multilib` mirrors | Custom repos | Small overlay | None published |
| AUR UX | `yay` preinstalled, first-class | AUR via Add/Remove Software | `yay`/`paru` + helpers | Terminal-first | `sigmaos-pm` wrappers exist; no AUR helper shipped |
| Installer | Calamares | Calamares | Calamares/custom | Custom script | `sigmaos-install` bash script |
| Desktop | KDE/Xfce/GNOME choice | GNOME | Heavy custom DEs | Hyprland | Hyprland only |
| Update UX | Terminal + notifier | GUI updater | GUI updaters | `omarchy-update` | `sigmaos-update` CLI + timer |
| Theming | Basic | GTK themes | Deep theming engines | `.theme` files, instant switch | waybar.css + hyprland.conf themes |
| Docs | Excellent wiki | Extensive wiki/forums | Wikis | Docs site | Single download page |
| Community | Strong forum | Large forum | Wikis/forums | Discord | None visible |
| Release cadence | Rolling | Rolling branches | Rolling | Rolling | Rolling, cadence TBD |

**Key insight:** every successful Arch derivative wins on ONE of three axes —
*minimal & transparent* (EndeavourOS), *polished & GUI-first* (Manjaro), or
*beautiful & opinionated* (Garuda/Omarchy). SigmaOS currently sits between
axes without fully committing to any. The plan below commits SigmaOS to the
**EndeavourOS + Omarchy hybrid**: minimal Arch-faithful base, Hyprland
opinionated desktop — and borrows Manjaro's update/installer polish.

---

## 2. Phase A — Package base parity (weeks 1–4)

### A1. Publish `repo.sigmaos` binary overlay
- Build a pacman binary repo (`repo-add`) containing only SigmaOS packages:
  `sigmaos-*` tools, themes, configs, `sigmaos-keyring`.
- Sign repo DBs with a dedicated SigmaOS GPG key; ship `sigmaos-keyring`
  package on the ISO (EndeavourOS `endeavouros-keyring` pattern).
- Mirror structure: `stable` + `unstable` overlay branches; Arch packages
  always track official mirrors.

### A2. AUR-first by default
- Preinstall `yay` (EndeavourOS/Omarchy choice) or `paru`, plus `base-devel`.
- Route `sigmaos-pacman`/`sigmaos-pm` AUR installs through the helper.
- Document "how to package SigmaOS tools as PKGBUILDs" in the Wiki — open
  packaging is the EndeavourOS community-growth trick.

### A3. `sigmaos-base` meta-package + transparency
- Meta-package listing everything SigmaOS adds beyond Arch `base`.
- Publish a "what's different from Arch" wiki page generated from package
  lists (EndeavourOS publishes exactly this).

### A4. Mirror & pacman defaults
- Auto mirror speed-test on first boot (EndeavourOS `reflector` pattern).
- Enable `multilib`, sane `pacman.conf`, color output, useful aliases.
- Document all `HoldPkg` pins in `iso.pacman.conf` with reasons + review dates.

**Exit:** `pacman -Syu` pulls overlay + Arch cleanly; `yay` works; a user can
audit every SigmaOS-added package.

---

## 3. Phase B — Installer parity (weeks 3–8)

### B1. Replace `sigmaos-install` with Calamares
- Calamares is the de-facto standard across EndeavourOS, Manjaro, Garuda,
  CachyOS, and Debian derivatives. Port partitioning/bootloader/user logic
  from `sigmaos-install` into Calamares modules.
- Features: guided + manual partitioning, LVM, Btrfs (+ optional Snapper/
  Timeshift-style snapshots via existing `90-sigmaos-snapshot.hook`),
  UEFI + BIOS, optional LUKS, locale/keyboard/user creation.

### B2. First-boot wizard
- Language, keyboard, timezone, user — what EndeavourOS delegates to the DE,
  SigmaOS should own via a small wizard or `sigmaos-welcome` extension.

### B3. Live session parity
- ISO boots to "Try SigmaOS" behaving identically to installed system.

**Exit:** install from ISO to bootable desktop without terminal; snapshots
work from first boot.

---

## 4. Phase C — Desktop & theming parity (weeks 6–12)

### C1. Commit to the hybrid identity
- **Keep Hyprland** as flagship (Omarchy proved this niche works) with a
  polished beginner preset (visible keybinds overlay, sensible gaps, tiled
  defaults).
- **Add one traditional session** (KDE Plasma, EndeavourOS-style) for users
  who want stacked windows and familiar settings.

### C2. Theming depth — learn from Omarchy/Garuda
- Existing `waybar.css` + `hyprland.conf` themes are the base; extend to:
  - GTK theme + icon theme + cursor + font set per theme,
  - Qt/Kvantum scheme for the Plasma session,
  - terminal palette sync (foot/kitty/ghostty),
  - optional plymouth/boot splash theming (Garuda's signature polish).
- Instant theme switching via one command — Omarchy's `.theme` file pattern
  is already half-built in `SigmaOS-kernel/src/omarchy/`.

### C3. GUI essentials (Manjaro borrow)
- `sigmaos-software`: GUI package manager over `pacman`/`yay`.
- `sigmaos-update` GUI mode: tray icon, changelog, notifications.
- `sigmaos-kernel-manager`: kernel install/remove GUI.
- `sigmaos-settings`: network/sound/display/power GUI frontends over the
  existing `sigmaos-*` CLIs.

### C4. Out-of-box hardware support
- `linux-firmware`, `sof-firmware`, media codecs, optional NVIDIA package —
  EndeavourOS ships `nvidia-open`/`nvidia-legacy` options in the installer.

**Exit:** theme switch changes the whole desktop in seconds; a KDE-comfortable
user can use SigmaOS without the terminal for daily tasks.

---

## 5. Phase D — Update & release UX parity (weeks 10–14)

### D1. Update channels
- Rolling `unstable` (default, EndeavourOS-style) + `stable` snapshot
  channel refreshed on a fixed cadence (Manjaro branch idea, lighter).
- `sigmaos-update` checks channel, shows changelog, snapshot-before-update
  via existing Btrfs hook.

### D2. Unattended security updates
- systemd timer for security-only updates (Debian `unattended-upgrades`
  equivalent) — differentiator vs. most Arch derivatives.

### D3. Release artifacts
- Signed ISOs, published checksums, `mkarchiso`-based reproducible build from
  git (replaces manual `work/iso-work/`).
- Named releases (`SigmaOS YY.MM`) even on rolling base, for download-page
  stability (Manjaro does exactly this).

**Exit:** update path is safe (snapshot + rollback), channels documented,
signed ISO downloadable.

---

## 6. Phase E — Docs & community parity (weeks 12–16)

### E1. Wiki as the handbook
- Install guide, theming guide, keybinds reference, FAQ, "coming from X"
  pages (EndeavourOS/Manjaro wikis are the bar).
- Auto-generated "packages vs. Arch" page from Phase A3.

### E2. Community plumbing
- GitHub Discussions or forum; contributors' guide for PKGBUILD packaging.
- Public roadmap + public ISO test reports (EndeavourOS publishes these).

### E3. VM-based ISO CI
- Extend `sigmaos-work/iso-test/`: boot, install in VM, smoke-test
  `sigmaos-pm`, `yay` install, update, snapshot/rollback.

**Exit:** docs answer top-20 questions; CI proves install→update→rollback;
community has a place to gather.

---

## 7. Positioning decision (needed before Phase C)

Pick ONE primary identity — trying to be all of EndeavourOS + Manjaro +
Garuda + Omarchy at once is how distros stall:

| Option | Identity | Trade-off |
|--------|----------|-----------|
| **A (recommended)** | "EndeavourOS for tiling" — minimal, transparent, Hyprland-native | Smaller audience, but defensible niche; Omarchy proved demand |
| B | Manjaro-style GUI-first with DE choice | Competes head-on with Manjaro; huge scope |
| C | Garuda-style heavy theming/polish | Highest polish cost, least Arch-faithful |

Phases A, B, D, E are identity-agnostic and should proceed regardless.
Phase C branches on this decision.

## 8. Sequencing

```
Phase A (packages) ──► Phase B (installer) ──► Phase C (desktop) ──► Phase E (docs/community)
                          │                        │
                          └──► Phase D (updates) ◄──┘   (D1/D2 can start after A)
```

- Phase A blocks B/C/D (they all consume the overlay repo).
- Positioning decision (Section 7) needed before Phase C starts.
- Highest-leverage single item: **B1 (Calamares installer)**.

## 9. First concrete actions

1. Verify `sigmaos-pm` dispatch + `tests/test_pm.sh` pass.
2. Scaffold `repo.sigmaos` layout and document key generation.
3. Inventory existing Calamares configs in `sigmaos-work/` to reuse.
4. Draft the "SigmaOS vs. Arch package diff" generator for the Wiki.

## 10. Decision log

- **2026-12-03 — Identity: Option A adopted as working decision** ("EndeavourOS
  for tiling" — minimal, transparent, Hyprland-native flagship). Rationale:
  the ISO already ships a Quickshell/Hyprland session with no competing DE;
  adding a second flagship session (Option B) is a large scope increase that
  can be revisited after Phase B lands. KDE Plasma remains a candidate
  *secondary* session post-installer, packaged separately so it never
  dilutes the default experience. Flag for maintainer confirmation.
- Base strategy (both gap plans): **Option A — stay Arch-based** with the
  signed `repo.sigmaos` overlay; no Debian rebase.
- Versioning: `SigmaOS YY.MM` quarterly point releases on the `stable`
  overlay branch; `unstable` tracks `main`.
