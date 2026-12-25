# SigmaOS → Omarchy Linux Gap-Closing Plan (NEW)

**Objective:** Prepare a plan to close the feature and parity gap between
`AaryanSinghChauhan09/SigmaOS` and Omarchy Linux (Arch + Hyprland), so SigmaOS
delivers Omarchy-class theming, menu/launcher, update, and overlay experiences
— while remaining SigmaOS-native.

**Constraint:** Change nothing in the codebase. This document is a plan only.

**Compliance (AGENTS.md):** GPL-3.0-or-later · No `unsafe` Rust · No hardcoded
secrets · `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo
fmt --check` clean · Single `main` branch; feature branches only for work
needing tests, merged after tests pass · Docs live in the GitHub Wiki; `docs/`
minimal staging content · SOLID, DRY, KISS, YAGNI; fail-fast errors; secure
defaults · Component manifest: `COMPONENT.toml`.

> **Framing note (per SigmaOS-kernel AGENTS.md):** SigmaOS keeps its own
> identity; this plan is about parity/compatibility with Omarchy's user-facing
> experience, not about importing foreign distro code or referencing upstream
> projects by name in shipped code.

---

## 1. Current baseline (evidence from repo)

| Item | Value |
|------|-------|
| Component | `sigmaos-dhcp-client` (`COMPONENT.toml`, `Cargo.toml`) |
| License | GPL-3.0-or-later |
| Branch | `main` (up to date with `origin/main`) |
| Build/test gate | `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check` — all clean |
| ISO repo | `sigmaos-repos/SigmaOS-ISO` (Arch-based live ISO, Hyprland desktop) |
| Omarchy-inspired SigmaOS components | `SigmaOS-omarchy-menu` (menu/panel manager, Stable); `SigmaOS-kernel/src/omarchy/` (Omarchy Command Parity Suite: theme parser, theme-set, update, menu); `omarchy_bar/` (Quickshell-inspired bar widgets); `omarchy_overlay/` (overlay panels); `omarchy_plugin/` (plugin manifest system) |
| Omarchy migration tool | `sigmaos-work/SigmaOS-windows-vm/migrate/omarchy_import/` (imports packages/themes from Omarchy trial images) |

Omarchy Linux characteristics observed from the codebase:
- Arch + Hyprland base
- `.theme` files: flat `KEY=VALUE` with color vars, wallpaper path, GTK/Qt scheme hints, terminal palette (color0..color15)
- Commands: `omarchy-theme-set`, `omarchy-update`, fuzzy `omarchy-menu` launcher
- System backgrounds at `/usr/share/omarchy/`
- AUR via `yay`; Flatpaks from Flathub
- Quickshell-inspired overlay panels and bar widgets

---

## 2. What "closing the gap" means

SigmaOS already reimplements Omarchy concepts natively in Rust. The gap is not
"make SigmaOS a copy of Omarchy." The gap is parity of the **user-facing
experience** SigmaOS already aims to provide:

1. **Theme system parity** — Omarchy-style `.theme` files, accent/wallpaper/palette handling, GTK/Qt scheme application.
2. **Menu/launcher parity** — Fuzzy app launcher equivalent to Omarchy's menu.
3. **Update tool parity** — Omarchy-style update command integrated with SigmaOS's `sigmaos-update`.
4. **Overlay/bar widget parity** — Quickshell-inspired panels and status bar widgets.
5. **Plugin/manifest parity** — Omarchy-style plugin manifests for extensibility.
6. **Migration path** — Import user packages/themes from an Omarchy trial image.

Where SigmaOS already has native implementations, the plan is to **harden,
test, and document** them to Omarchy-class quality. Where SigmaOS lacks a
feature, the plan is to **add it natively** (Rust, GPL-3.0-or-later, no
`unsafe`).

---

## 3. Gap inventory: Omarchy vs SigmaOS today

| Area | Omarchy reference | SigmaOS today | Gap |
|------|-------------------|---------------|-----|
| Base | Arch + Hyprland | Arch + Hyprland (ISO) | Aligned |
| Theme files | `.theme` KEY=VALUE (color, wallpaper, palette, GTK/Qt hints) | `SigmaOS-kernel/src/omarchy/` theme parser exists | Parser exists; GTK/Qt scheme application + theme-setter command not shipped |
| Menu launcher | Fuzzy `omarchy-menu` | `SigmaOS-omarchy-menu` (Stable) | Exists; needs integration testing + docs |
| Update tool | `omarchy-update` | `sigmaos-update` CLI + timer | Concept parity; Omarchy-style UX not documented |
| Overlay panels | Quickshell-inspired (image picker, emoji, clipboard, reminders, background switcher) | `omarchy_overlay/` panel model exists | Model exists; no shipped panel implementations |
| Bar widgets | Quickshell-inspired (clock, network, audio, bluetooth, power, weather, media, update, workspaces) | `omarchy_bar/` widget model exists | Model exists; no shipped widget implementations |
| Plugin system | Plugin manifest architecture | `omarchy_plugin/` manifest system exists | Model exists; no registry or shipped plugins |
| Migration | Import packages/themes from trial image | `omarchy_import/packages.py` exists | Tool exists; needs hardening + tests |
| System backgrounds | `/usr/share/omarchy/` | Not present in SigmaOS ISO | Missing |
| Docs | Omarchy docs/wiki | SigmaOS GitHub Wiki | Doc gap for Omarchy parity features |
| Component manifests | Not applicable | `COMPONENT.toml` per component | Aligned |

---

## 4. Remediation plan (by category)

### 4.1 Theme system parity

- Ship a `sigmaos-theme-set` command (native Rust) that parses Omarchy-compatible `.theme` files and applies wallpaper, accent, background, foreground, and terminal palette.
- Add GTK/Qt scheme hint application from theme files.
- Ship default SigmaOS themes (dark/light) under `/usr/share/sigmaos/themes/`.
- Add `sigmaos-theme-picker` integration (already present in ISO) to list/apply themes.
- Tests: theme parser round-trip, invalid input handling, palette bounds.

### 4.2 Menu/launcher parity

- Harden `SigmaOS-omarchy-menu` (already Stable) with integration tests.
- Document fuzzy app discovery from `.desktop` files.
- Ensure POSIX sh compatibility (`bash -n`) per component AGENTS.md.
- Add `--apps` listing and launch flows.

### 4.3 Update tool parity

- Align `sigmaos-update` UX with Omarchy-style update command (clear progress, summary, rollback hint via `sigmaos-snapshot`).
- Add pre-update Btrfs snapshot integration (already architected via pacman hooks).
- Document update cadence and security-only vs full updates.

### 4.4 Overlay & bar widget parity

- Ship reference overlay panels: image picker, emoji picker, clipboard manager, reminders, background switcher.
- Ship reference bar widgets: clock, network, audio, bluetooth, power, weather, media, system update, workspaces.
- Implement `OverlayPanel` state machine (Hidden → Summoned → Visible → Loading) and `BarWidget` position model (Left/Center/Right).
- Tests: state transitions, widget enable/disable, config round-trip.

### 4.5 Plugin system parity

- Define plugin manifest schema (already modeled in `omarchy_plugin/`).
- Build a plugin registry/loader that discovers and activates plugins (OnDemand / OnStartup / KeepLoaded).
- Ship reference plugins for bar widgets, overlays, and menu extensions.
- Tests: manifest validation, activation modes, entry-point resolution.

### 4.6 Migration path

- Harden `omarchy_import/packages.py`: repo vs AUR vs flatpak classification, invalid-entry handling, service/group reporting.
- Add theme import from `/usr/share/omarchy/` backgrounds.
- Tests: package classification, empty-plan handling, invalid-entry counting.

### 4.7 Documentation

- GitHub Wiki (per AGENTS.md): theming guide, menu usage, update workflow, overlay/widgets, plugin authoring, migration from Omarchy trial image.
- Keep `docs/` minimal staging content only.
- `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date per component AGENTS.md.

---

## 5. Phase plan

| Phase | Focus | Timeframe |
|-------|-------|-----------|
| 1 — Foundation | Harden `SigmaOS-omarchy-menu` tests; theme parser round-trip tests; document Omarchy parity components on Wiki | Weeks 1–3 |
| 2 — Theme & update | Ship `sigmaos-theme-set` + default themes; align `sigmaos-update` UX with snapshot rollback hint; GTK/Qt scheme application | Weeks 4–7 |
| 3 — Overlay & bar | Ship reference overlay panels and bar widgets; state machine + widget model tests | Weeks 8–11 |
| 4 — Plugin & migration | Plugin registry/loader + reference plugins; harden `omarchy_import` migration tool; migration docs | Weeks 12–15 |
| 5 — Polish | Integration testing across all Omarchy parity features; Wiki completion; release notes | Weeks 16–18 |

---

## 6. Risks & mitigation

| Risk | Mitigation |
|------|------------|
| Drifting from SigmaOS identity | Keep all code and docs SigmaOS-native; no foreign distro references in shipped code (per SigmaOS-kernel AGENTS.md). |
| Over-engineering | Apply KISS/YAGNI; ship only reference panels/widgets/plugins that users actually need. |
| Theme application breaking GTK/Qt apps | Fail-fast on invalid theme files; secure defaults; test scheme application on a sample app set. |
| Migration tool data loss | `packages.py` only reports services/groups (no changes); package installs use `yay`/Flatpak with user confirmation. |
| Small team bandwidth | Phase scope tightly; merge only after tests pass on `main`. |

---

## 7. Definition of done (gap closed)

SigmaOS is considered Omarchy-parity when:

1. Users can apply Omarchy-compatible `.theme` files via `sigmaos-theme-set` (wallpaper, accent, palette, GTK/Qt hints).
2. A fuzzy menu launcher (`sigmaos-omarchy-menu`) discovers and launches apps from `.desktop` files, tested and documented.
3. `sigmaos-update` provides clear update UX with pre-update Btrfs snapshot and rollback hint.
4. Reference overlay panels (image picker, emoji, clipboard, reminders, background switcher) and bar widgets (clock, network, audio, bluetooth, power, weather, media, update, workspaces) ship and are tested.
5. A plugin manifest system with registry/loader ships, with reference plugins for bars, overlays, and menu.
6. The Omarchy trial-image migration tool imports packages/themes and reports services/groups without data loss.
7. All parity features documented on the GitHub Wiki; `COMPONENT.toml`, `README.md` (`## See Also`), `tools-sigmaos.sh` current.

---

## 8. Process rules (per AGENTS.md)

All gap-closing work must comply with the component manifest and process rules:

- **Branch model:** Single `main` branch. Feature branches only for work needing tests; merge to `main` only after `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, and `cargo fmt --check` all pass.
- **Build/test gate:** Every change must pass `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check` before merge.
- **Shell components:** Run `bash -n` on scripts; `./sigmaos-omarchy-menu --help` and `--apps` before committing (`SigmaOS-omarchy-menu` AGENTS.md).
- **Kernel components:** `cargo test --offline` (with `--lib` for `#![no_std]` crates) before committing (`SigmaOS-kernel` AGENTS.md).
- **Docs:** Long-form documentation lives in the GitHub Wiki; keep `docs/` to minimal staging content.
- **Design:** SOLID, DRY, KISS, YAGNI; fail-fast errors; secure defaults.
- **Manifest:** Each component ships a `COMPONENT.toml` (see root `COMPONENT.toml`: `branch = "main"`, `docs = "github-wiki"`, `license = "GPL-3.0-or-later"`).

---

*This plan complements the separate "ready-to-use OS" plan (SigmaOS vs Mint/Debian user experience) and the SigmaOS→Arch gap-closing plan. This one closes the SigmaOS↔Omarchy user-experience parity gap. No code was changed — this is a plan only.*
