# SigmaOS → Arch Gap-Closing Plan

**Goal:** Identify where SigmaOS diverges from or lags behind its upstream base (Arch Linux), and close those gaps so SigmaOS is a well-aligned, first-class Arch derivative — while keeping SigmaOS-specific value (Hyprland desktop, Btrfs snapshot/rollback, GUI installer tooling, sigmaos-* utilities).

**Scope:** Packaging, repositories, build infrastructure, configuration standards, AUR participation, signing/security, documentation, and community alignment.

**Constraints (AGENTS.md):** GPL-3.0-or-later · No `unsafe` Rust · No hardcoded secrets · Build/test: `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check` · Single `main` branch; feature branches only for work needing tests, merged after tests pass · Docs live in the GitHub Wiki; keep `docs/` minimal staging content · SOLID, DRY, KISS, YAGNI; fail-fast errors; secure defaults · Component manifest: `COMPONENT.toml` (`branch = "main"`, `docs = "github-wiki"`).

---

## 1. What "closing the gap" means

SigmaOS is Arch-based: it uses `pacman`, Arch mirrors, the `archlinux-keyring`, and an 805-package ISO list drawn from Arch repos. The "gap" is not "make SigmaOS identical to Arch" (Arch is a minimal rolling distro with no default desktop). Rather, it means:

- **Where SigmaOS should match Arch:** package sources, keyring, base system standards, build reproducibility, filesystem hierarchy, init/systemd conventions, `makepkg`/`pacman` behavior.
- **Where SigmaOS should deliberately diverge:** curated stable overlay, desktop defaults, SigmaOS tools (`sigmaos-install`, `sigmaos-snapshot`, `sigmaos-update`, `sigmaos-secureboot`), Hyprland configuration.

Closing the gap = removing accidental divergence, absorbing Arch improvements promptly, and contributing back where appropriate.

---

## 2. Gap analysis: Arch vs SigmaOS today

| Area | Arch Linux (reference) | SigmaOS today | Gap |
|------|------------------------|---------------|-----|
| Package manager | `pacman` + `makepkg` + `abs` | `pacman` present; no `makepkg`/build chroot documented | Missing dev tooling |
| Repositories | core/extra/multilib + AUR | Arch mirrors + local `HoldPkg` pins | No SigmaOS binary repo server; no AUR helper configured |
| Package signing | `archlinux-keyring`, signed DBs/packages | `archlinux-keyring` present; SigmaOS overlay signing TBD | SigmaOS packages not signed |
| Base system | `base` meta-package, `base-devel` | Present in ISO package list | No documented `sigmaos-base` split from Arch `base` |
| Build system | `devtools` (`archbuild`, `makechrootpkg`), reproducible builds | ISO built from `work/iso-work/` (manual dir) | No reproducible build pipeline from git |
| Init | systemd | systemd | Aligned |
| Filesystem layout | Filesystem Hierarchy Standard | Mostly aligned | Custom `/usr/local/bin` tools OK; no audit |
| Bootloader | GRUB / systemd-boot / refind | GRUB (UEFI) in installer; syslinux on ISO | Aligned enough; document choices |
| Kernel | `linux` (latest stable) | `linux 7.3.5.arch1-1` + firmware | Aligned; pinning policy TBD |
| AUR | Official, community-maintained | Not configured | Users can't easily use AUR |
| Documentation | Arch Wiki (comprehensive) | Single `download.html` link | Large doc gap |
| Release model | Rolling (continuous) | Rolling base + TBD stable overlay | Release cadence not defined |
| Security updates | Prompt via `pacman -Syu` | `sigmaos-update` CLI + timer | No CVE tracking / security advisory process |
| ISO images | Official monthly-ish ISOs, signed | ISO built; signing TBD | No signed, published release images |
| Bug tracker | bugs.archlinux.org | None | No issue tracker |
| Packaging participation | Anyone can submit PKGBUILDs | No packaging guidance | SigmaOS-specific packages not contributed upstream |

---

## Process rules (per updated AGENTS.md)

All gap-closing work must comply with the component manifest and process rules:

- **Branch model:** Single `main` branch. Feature branches only for work that needs tests; merge back to `main` only after `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, and `cargo fmt --check` all pass.
- **Build/test gate:** Every PR/change must pass `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check` before merge.
- **Docs:** Long-form documentation lives in the GitHub Wiki. Keep `docs/` to minimal staging content only.
- **Design principles:** SOLID, DRY, KISS, YAGNI; fail-fast errors; secure defaults.
- **Manifest:** Each component ships a `COMPONENT.toml` (see root `COMPONENT.toml`: `branch = "main"`, `docs = "github-wiki"`, `license = "GPL-3.0-or-later"`).

## 3. Gap categories & remediation

### 3.1 Package base & repository alignment

**Close:** Make SigmaOS's package sources a strict superset of Arch's, not a fork.

- [ ] Keep `[core]`, `[extra]`, `[multilib]` pointing at official Arch mirrors (already done in `iso.pacman.conf`).
- [ ] Add a documented `sigmaos-stable` overlay repo with `SigLevel = PackageRequired`; sign packages with a SigmaOS key.
- [ ] Publish `sigmaos-keyring` package (like `archlinux-keyring`) so users trust SigmaOS packages by default.
- [ ] Define `HoldPkg` policy explicitly: only `pacman`, `glibc`, `linux`, `systemd`, `sigmaos-base` are held; everything else tracks Arch unless pinned for testing.
- [ ] Remove the build-time `IgnorePkg` leak noted in `sigmaos-install` (sed line) — ensure the installed `pacman.conf` never carries stray pins.
- [ ] Add `makechrootpkg`/`devtools` to the build image so SigmaOS packages are built in clean chroots, not on the live system.

### 3.2 Build & release infrastructure

**Close:** Build SigmaOS from git, reproducibly, like Arch's ISO/releng.

- [ ] Convert `work/iso-work/` (hand-populated) into declarative build scripts: `packages.x86_64`, `airootfs` overlay, `pacman.conf`, profile.
- [ ] CI builds ISO on every push + nightly; publishes `sha256sum` + `.sig`.
- [ ] Track ISO version as `YYYY.MM` and record which Arch snapshot (core/extra/repo dates) each ISO was built against.
- [ ] Add regression test: boot ISO in QEMU, run `pacman -Syu` inside, verify no file conflicts with Arch packages.

### 3.3 Configuration & standards compliance

**Close:** Ensure the installed system looks and behaves like Arch where it matters.

- [ ] Filesystem layout audit: `/usr`, `/etc`, `/var` conform to FHS; no SigmaOS-only top-level dirs outside `/usr/local`, `/opt`, `/srv`.
- [ ] `mkinitcpio.conf`, `locale.gen`, `vconsole.conf`, `hostname` follow Arch conventions.
- [ ] `pacman.conf` on the installed system matches Arch defaults (minus SigmaOS overlay entries).
- [ ] `systemd` units follow Arch naming; SigmaOS units live in `/usr/lib/systemd/system/` and use `.service`/`.timer` correctly (already mostly done).
- [ ] Document every deliberate deviation from Arch defaults (e.g., Btrfs default, Hyprland default desktop, `sigmaos-update.timer`).

### 3.4 AUR & packaging participation

**Close:** Let SigmaOS users use the AUR and let SigmaOS contribute packages.

- [ ] Ship an AUR helper (e.g., `paru` or `yay`) or document manual AUR workflow (`makepkg -si`).
- [ ] Add `base-devel` + `git` to default install (already in package list).
- [ ] Create a `sigmaos-packaging` guide: how to write PKGBUILDs for SigmaOS overlay, where to submit them, how they get signed and published.
- [ ] Consider submitting broadly-useful SigmaOS packaging (e.g., `sigmaos-dhcp-client` PKGBUILD) to the AUR so non-SigmaOS Arch users can install it.

### 3.5 Signing & security

**Close:** Match Arch's supply-chain trust model.

- [ ] Generate SigmaOS package signing key; publish `sigmaos-keyring`.
- [ ] Sign ISO images and package databases.
- [ ] `sigmaos-secureboot` (sbctl MOK) documented as the Secure Boot path; verify signed EFI binaries boot with SB enabled.
- [ ] CVE monitoring: subscribe to Arch security advisories; patch or pin affected SigmaOS packages within SLA (e.g., critical CVEs within 72h).

### 3.6 Documentation & community

**Close:** Provide Arch-level docs so users and packagers can self-serve.

- [ ] Port/write a SigmaOS wiki on the GitHub Wiki (per AGENTS.md): installation, repository use, AUR, snapshot/rollback, Secure Boot, customizing Hyprland. Map Arch Wiki articles to SigmaOS equivalents with "Arch → SigmaOS" notes where they differ; keep `docs/` minimal staging content only.

### 3.7 Release model alignment

**Close:** Define how SigmaOS relates to Arch rolling.

- [ ] Option A (recommended): Track Arch rolling closely; SigmaOS overlay only overrides when Arch breaks something SigmaOS needs (desktop, snapshot tooling). New ISO every 1–3 months.
- [ ] Option B: Periodic stable snapshots (like Manjaro stable). Test Arch updates in a staging repo before promoting.
- [ ] Document the chosen model clearly; avoid silent divergence where users can't tell if their system is "Arch or SigmaOS."

---

## 4. Phase plan

### Phase 1 — Transparency (Weeks 1–4)
- [ ] Initialize git repos + move `sigmaos-repos/SigmaOS-ISO` contents in.
- [ ] Document the exact Arch package snapshot each ISO build uses (`pacman -Q` list + repo timestamps).
- [ ] Publish ISO signing key + checksums; require `SigLevel = PackageRequired` for SigmaOS overlay.
- [ ] Add CI: build ISO from clean checkout, run `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check`, shellcheck, secret scan.

### Phase 2 — Parity (Months 2–4)
- [ ] Declarative build scripts replacing manual `work/iso-work/`.
- [ ] `sigmaos-keyring` package + signed overlay repo.
- [ ] AUR helper + `base-devel` on default install.
- [ ] Document all deliberate Arch deviations; remove accidental ones (stray `IgnorePkg`, non-standard paths).

### Phase 3 — Participation (Months 5–7)
- [ ] Packaging guide + `sigmaos-dhcp-client` PKGBUILD submitted to AUR.
- [ ] Wiki/docs site with Arch ↔ SigmaOS mapping.
- [ ] Public bug tracker + `sigmaos-doctor` bug-report integration.
- [ ] CVE monitoring and patch SLA.

### Phase 4 — Steady state (Months 8+)
- [ ] Regular ISO releases tied to Arch snapshots.
- [ ] Stable overlay with tested, signed updates.
- [ ] Community packaging contributions accepted and reviewed.

---

## 5. Risks & mitigation

| Risk | Mitigation |
|------|------------|
| Falling behind Arch (rolling base moves fast) | Sync to latest Arch snapshot in CI weekly; test upgrades before releasing. |
| Overlay packages conflict with Arch updates | Use `HoldPkg` sparingly; version-pin only what SigmaOS depends on; test in clean chroot. |
| Small team can't maintain keyring + builds | Automate signing in CI; use hardware-backed key if possible; delegate to trusted contributors. |
| Users confuse SigmaOS with pure Arch | Prominent "based on Arch" branding; `uname`/`os-release` identifies as SigmaOS; docs explain differences. |

---

## 6. Definition of done (gap closed)

SigmaOS is considered "Arch-aligned" when:

1. A user can install SigmaOS, enable the SigmaOS overlay, and run `pacman -Syu` to receive both Arch updates and SigmaOS updates with signed packages.
2. An Arch user can install `sigmaos-keyring`, add the SigmaOS repo, and use SigmaOS-specific packages without breaking their Arch system.
3. A SigmaOS developer can build the ISO from a clean git checkout with one command, and the resulting ISO boots, installs, and updates.
4. Every deliberate SigmaOS deviation from Arch defaults is documented in one place.
5. `sigmaos-dhcp-client` (and other SigmaOS tools) are installable from the AUR by any Arch user.

---

*This plan complements the earlier "ready-to-use OS" plan. This one closes the SigmaOS↔Arch technical gap; the other closes the SigmaOS↔Mint/Debian user-experience gap. Both respect AGENTS.md: GPL-3.0-or-later, no `unsafe`, no hardcoded secrets, `cargo clippy -- -D warnings` + `cargo fmt --check` clean, single `main` branch, docs in GitHub Wiki, `COMPONENT.toml` manifest.*
