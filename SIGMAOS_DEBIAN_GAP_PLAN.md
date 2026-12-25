# SigmaOS → Debian Linux Gap-Closing Plan

**Objective:** Make the Debian edition of SigmaOS — not the Arch flagship —
a true, installable Debian derivative, at parity with upstream Debian on
install, updates, security, and release trust. Borrow Debian's process for
the Arch image; do not claim the Arch image *is* Debian-compatible.

**Target model:** LMDE-style derivative — Debian `trixie` (13) base +
a signed, minimal `sigmaos-*` overlay repo. No forked Debian packages,
no custom kernel, no held-back updates.

**Repos in scope:** `SigmaOS-ISO` (Debian live image + installer),
`SigmaOS` (control plane / Rust tools), `SigmaOS-changelog` (this repo —
release notes), a new `SigmaOS-pkgs-deb` (`.deb` overlay, cf. the Arch
`SigmaOS-pkgs`).

**Constraints (AGENTS.md):** GPL-3.0-or-later · no `unsafe` Rust · no
hardcoded secrets · `cargo build/test`, `cargo clippy -- -D warnings`,
`cargo fmt --check` clean · docs in GitHub Wiki, `docs/` minimal.

---

## 1. Baseline — verified 2026-12-16

| Item | SigmaOS today | Debian (trixie, stable since 2025-08) |
|---|---|---|
| Debian image | `SigmaOS-ISO/iso/debian-live`: live-build, XFCE, `task-xfce-desktop`, `firefox-esr`, firmware-* incl. non-free, AppArmor, UFW, NetworkManager | Official live images + `debian-installer` (d-i) from same archive |
| Installable? | **No.** `--debian-installer none`; README: Debian installation not supported; `sigmaos-install` targets Arch only | Guided/non-interactive install, UEFI+BIOS, LUKS/LVM, preseed |
| Base pinning | `--distribution stable` (floating — silently becomes the next release, e.g. forky) | Named suite `trixie` + point releases `13.x`, `snapshot.debian.org` for reproducibility, ~5 yr security support |
| SigmaOS packages on Debian | None as `.deb`. Tools ship as live `includes.chroot` scripts / Rust binaries built ad hoc | `dak`-managed signed archive, `lintian`/`piuparts`/`autopkgtest` gated |
| Apt repo | None for SigmaOS; no `sources.list.d`, no archive keyring | `deb.debian.org` + `security.debian.org`, signed `Release`, keyring packages |
| Updates/security | Arch side has snapshot-timer; Debian side: none (no `unattended-upgrades` profile, no CVE mapping for SigmaOS pkgs) | Security team, `trixie-security`, unattended-upgrades, DSA advisories |
| Release artifact | CI artifact only (`debian-live-build.yml`, 14-day retention), `sha256` sidecar, unsigned | Signed ISO + signed `SHA256SUMS`, reproducible-builds verified |
| Kernel/boot | Debian kernel (good), but no installed-system Secure Boot story (shim/grub chain unused without installer) | Signed kernel + shim, Secure Boot out of the box |
| QA | QEMU boot-smoke verifies only the live-credential service | `piuparts` (install/upgrade), `autopkgtest`, migration gating in `testing` |
| Architectures | amd64 only | amd64, arm64, armhf, riscv64, … (official ports) |
| Desktop parity | Debian: XFCE/X11 vs Arch flagship Hyprland/Wayland — divergent defaults (PulseAudio in pkg list vs PipeWire on Arch side) | One DE per image, consistent defaults |

**Already-good (keep):** live-build profile in git, `--validate-only`
check, QEMU boot test, per-boot random live password held only in `/run`,
locked root, no SSH in Debian image, Firmware incl. non-free-firmware.

---

## 2. Strategic decision (Phase 0 gate, week 1)

Record as an ADR in `SigmaOS-ISO/docs/adr/`; the plan assumes **A**:

- **A (recommended) — Debian Edition as a second, LMDE-style image.**
  Arch/Hyprland stays flagship; Debian/XFCE becomes installable and
  gets full Debian process parity. Matches existing inventory.
- **B — Rebase SigmaOS entirely onto Debian.** Rejected for now:
  discards the working Arch ISO/installer and contradicts
  `SIGMAOS_DISTRIBUTION_GAP_PLAN.md` §9. Revisit only if A proves
  unmaintainable for a solo maintainer.
- **C — Arch only, borrow Debian process.** Already planned elsewhere;
  does not close the *Debian* gap users actually hit (no `.deb`, apt).

Also decide in Phase 0: name it **"SigmaOS Debian Edition"** with a
trademark disclaimer ("not affiliated with Debian; Debian is a
registered trademark of SPI") — required for any derivative. Support
window statement: "follows trixie security support (~5 years from
2025-08); SigmaOS overlay point-releases track Debian `13.x`."

**Exit criteria:** ADR merged; codename pinned in writing; trademark +
support pages live in wiki.

---

## 3. Phase 1 — Pin & reproduce the base (weeks 1–4)

Goal: a Debian build that cannot silently change under you.

| # | Step | Details |
|---|---|---|
| 1.1 | Pin codename, never `stable` | `lb config --distribution trixie --archive-areas "main contrib non-free non-free-firmware"` in both `auto/config` and `scripts/build_debian_live.sh` (they currently duplicate the call — generate one from the other). |
| 1.2 | Pin the archive snapshot | Build against `snapshot.debian.org/archive/debian/<date>T000000Z/`; record the date + `SOURCE_DATE_EPOCH` in the image (`/etc/sigmaos-release`). Bump deliberately per Debian point release. |
| 1.3 | Build manifest | Emit `dpkg-query -W`, `apt-cache policy`, and the live-build `config/` into a `*.manifest.txt` beside the ISO. |
| 1.4 | Reproducibility check | CI builds twice from the pinned snapshot; fail if SHA-256 differs unexplained. Fix known nondeterminism (timestamps in squashfs/xorriso via `lb` options). |
| 1.5 | Hygiene | Replace `pulseaudio`/`pavucontrol` with PipeWire stack available in trixie (`pipewire`, `wireplumber`); keep `firmware-*` list, add `firmware-sof-signed` if trixie packaging allows. |

**Exit criteria:** two clean builds → identical SHA-256 (or a written,
accepted diff list); manifest published; no `stable` string left in the
Debian profile (grep gate in CI).

## 4. Phase 2 — Signed `.deb` overlay repo (weeks 3–8)

Goal: SigmaOS tools on Debian installed by `apt`, not copied in by hand.
This is the single largest structural gap vs Debian.

| # | Step | Details |
|---|---|---|
| 2.1 | Package the Debian-needed tools | `sigmaos-doctor`, `sigmaos-welcome`, `sigmaos-live-password`+service, `sigmaos-changelog`, theme assets. Standard `debian/` (`control`, `changelog`, `rules` via `dh`, compat ≥13), built with `sbuild` in a trixie schroot — never `dpkg-buildpackage` on the host. Rust crates: `cargo` build profile in `rules`, upstream tarball = git tag. |
| 2.2 | Meta-packages only for composition | `sigmaos-base` (Depends: the tools + `apt-listchanges`, `unattended-upgrades`, `needrestart`), `sigmaos-desktop-xfce` (Recommends: task-xfce set already in the live list). No shipped binaries forked from Debian packages. |
| 2.3 | Repo tooling | `reprepro` (or `aptly`) publishing suite `trixie-sigmaos`; `dak`-style discipline-lite: incoming → lintian → signed `Release`/`InRelease`. Host at `pkgs.sigmaos.org/debian/` alongside the Arch overlay. |
| 2.4 | Keyring, modern way | `sigmaos-archive-keyring` package shipping `/usr/share/keyrings/sigmaos-archive-keyring.gpg`; sources use `signed-by=`. **Never** `apt-key`. GPG key custody documented (offline master, CI signing subkey) — currently an open maintainer decision in the Arch plan; close it here. |
| 2.5 | QA gates in CI | `lintian` (error = fail), `piuparts` install+upgrade from previous point release, `autopkgtest` smoke (each CLI: `--help`, exit codes, JSON mode where present). |
| 2.6 | Live image consumes the repo | `sigmaos.list.chroot` shrinks to meta-packages; `includes.chroot` keeps only the credential service until it too is packaged (2.1). Installed system and live system then have identical SigmaOS content. |

**Exit criteria:** on a clean trixie VM, `apt install sigmaos-base`
works from the signed repo; `apt-cache policy` shows SigmaOS origin;
lintian/piuparts/autopkgtest green in CI.

## 5. Phase 3 — Installable image (weeks 6–12) ★ highest leverage

Goal: boot → install → reboot → desktop, no terminal, < 20 min.
One-week spike first, then commit to one path:

- **Path A (recommended): Calamares with Debian backend** reusing the
  existing `sigmaos-install` partitioning logic already ported for Arch,
  copying the live squashfs and then installing kernel/grub/firmware
  from trixie + the SigmaOS repo. Fastest to a coherent UX; matches Arch.
- **Path B: `debian-installer` preseed** (`--debian-installer live`/
  `daily`-style d-i components on the live build). Most Debian-native,
  best unattended installs, worst customisation. Choose B only if
  preseed-only installs (CI-friendly) outweigh GUI polish.

Either way: UEFI **and** BIOS, LUKS + LVM/Btrfs/ext4, guided + manual,
keyboard/locale/timezone/mirror, non-free-firmware toggle (default on —
the live list already assumes it), NVIDIA opt-in (2.5/§6), user creation
with strength check (**never** copy `liveuser` credentials — the Arch
installer's per-boot-credential lesson), Secure Boot via Debian's
signed shim/grub/kernel chain (do not re-sign a custom kernel — there
is none), offline install from ISO media first.

**Exit criteria:** QEMU/KVM CI job: ISO → automated install → reboot →
autologin-free login → `apt update && apt dist-upgrade` clean →
`snapper`-free rollback story documented (Debian has no snapshot hook;
document `apt` downgrade limits honestly). Bare-metal smoke test logged.

## 6. Phase 4 — Updates & security parity (weeks 10–16, overlaps 3)

| # | Step | Details |
|---|---|---|
| 4.1 | Sources on installed systems | `trixie`, `trixie-updates`, `trixie-security` (`security.debian.org`), `trixie-sigmaos` — pinned by codename in the keyring/sources shipped by the installer. |
| 4.2 | Unattended security updates | Ship `unattended-upgrades` config: `Debian-Security` + SigmaOS-security origin only, auto-reboot off, `needrestart` integration. Timer proven in VM CI. |
| 4.3 | Security process | `SECURITY.md` reporting address (exists), a public tracker page mapping open CVEs → shipped SigmaOS package versions, embargo/coordinated-disclosure note. Debian's DSA format is the template. |
| 4.4 | Changelog discipline | **`sigmaos-changelog` (this repo) must emit Debian `debian/changelog` format** (`dpkg-parsechangelog`-valid, `UNRELEASED` → codename + urgency) in addition to its rolling JSON — it is already the fleet's changelog tool and the recent commits here are Debian-parity ports (lintian, dpkg-*). Wire it into Phase 2.1 packaging. |
| 4.5 | Point-release cadence | SigmaOS Debian point release within 2 weeks of each Debian `13.x`, tested upgrade path (previous → current) in CI before publishing. No `HoldPkg`-style pinning of Debian packages, ever. |

**Exit criteria:** fresh install and previous-point-release upgrade both
pass `apt dist-upgrade` + unattended-security simulation in CI.

## 7. Phase 5 — Desktop & hardware parity (weeks 8–16)

- **Session story, stated plainly:** Debian Edition is XFCE/X11 today;
  Arch is Hyprland/Wayland. Either add a Wayland session
  (`labwc`/`sway` + `xfce4` Wayland caveats) or document the split as
  intentional (stability edition vs flagship). Do not silently ship two
  different defaults for audio/display (see 1.5).
- **Apps OOTB:** Firefox ESR (present), LibreOffice, VLC/GStreamer
  (present; `gstreamer1.0-plugins-bad` only behind the non-free toggle
  with a licence note), CUPS printing, Bluetooth (`bluez` + GUI),
  suspend/lid validated via `sigmaos-doctor` checks (extend doctor's
  Debian profile: Wi-Fi, BT, suspend, printer — top-10 support list).
- **Drivers:** firmware set already good; add installer detection
  (inxi-style report) and opt-in `nvidia-driver` (non-free) — detection
  only, no automatic proprietary install.
- **Accessibility/i18n:** `at-spi2-core` present; add Orca + large-text
  to the default install, installer keyboard-navigable, ≥5 installer
  languages (reuse the Arch side's 50-locale tree where strings match).

**Exit criteria:** published parity checklist (live vs installed vs
Arch flagship) with every row ✅/documented-difference.

## 8. Phase 6 — Release engineering & trust (weeks 12–20)

| # | Step | Details |
|---|---|---|
| 6.1 | Signed, published artifacts | GPG-signed ISO + signed `SHA256SUMS` on the Releases page (not just CI artifacts); split-part upload only if >2 GiB (Arch constraint, keep the pattern). |
| 6.2 | Mirrors | Origin `pkgs.sigmaos.org` + documented `snapshot.debian.org` fallback for Debian packages; mirror-status page once a second mirror exists. |
| 6.3 | QA borrowing from Debian | `sbuild`, `lintian`, `piuparts`, `autopkgtest`, `ratt` rebuild checks for Rust revdeps — adopt as CI jobs, don't reinvent. |
| 6.4 | Release notes & handbook | Generated from Debian changelogs (§4.4); wiki: install, upgrade (point & codename — incl. the future trixie→forky freeze/migration), known issues, "coming from Debian" page. |
| 6.5 | Architectures | amd64 only until Phase 3 exits; then arm64 via `sbuild` on a self-hosted builder. Declare unsupported arches honestly on the download page. |

**Exit criteria:** a stranger can verify the ISO signature, install,
receive security updates unattended, and upgrade across one Debian
point release — the six-point test in `SIGMAOS_READY_TO_USE_PLAN.md` §10,
applied to the Debian image.

---

## 9. Sequencing

```
Phase 0 (ADR) ─► Phase 1 (pin/reproduce) ─► Phase 2 (.deb repo) ─► Phase 3 (installer) ─► Phase 6 (signed releases)
                              └──────────────┴──────────────┴──► Phase 4 (updates/security)
                                                     Phase 5 (desktop parity) overlaps 3–4
```

Phase 3 is the critical path; Phase 2 can start before the Phase 3
spike concludes. Solo maintainer: ~5 months part-time; small team: ~3.

## 10. Explicit non-goals

- No forked/patched Debian packages; no custom kernel (Debian signed
  kernel only); no `sid`/`testing` end-user image.
- No Debian rebase of the Arch flagship (Path B, §2) unless A fails.
- No arm64/riscv promises before amd64 install+upgrade CI is green.
- No claiming `./build_debian_live.sh` output is "installable" until
  Phase 3 exits — docs must say "live only" until then.

## 11. Risks

| Risk | Mitigation |
|---|---|
| `stable`→next-release jump breaks the live profile | 1.1/1.2 codename+snapshot pin, grep gate |
| Solo-maintainer overload (20 phases × 2 bases) | Debian Edition is meta-packages + installer config only; hard non-goals §10 |
| GPG key custody loss | Offline master key, documented in Phase 2.4 before first signed release |
| XFCE/X11 ages vs Wayland flagship | Explicit session decision in Phase 5; don't chase parity by adding Hyprland-to-Debian half-ways (trixie has Hyprland pkg — optional later) |
| Calamares-on-Debian rough edges | Phase 3 spike compares Path A vs B on one criterion: unattended CI install |

## 12. First 10 concrete actions

1. Merge the §2 ADR (Path A) + trademark/support-window wiki pages.
2. Replace `stable`→`trixie` in `auto/config` + `build_debian_live.sh`; delete the duplication.
3. Add snapshot pin (1.2) + manifest emission (1.3) to the Debian CI job.
4. Swap PulseAudio→PipeWire packages in `sigmaos.list.chroot` (1.5).
5. Scaffold `SigmaOS-pkgs-deb`: `reprepro` layout, `trixie-sigmaos` suite, keyring package (2.3–2.4).
6. Package `sigmaos-changelog` first (it is this repo): `debian/changelog` emission (4.4) + `sbuild` trixie build + lintian gate (2.1/2.5).
7. Package `sigmaos-doctor` + live-credential service; shrink `includes.chroot` accordingly (2.6).
8. Run the Phase 3 Path A/B spike; record decision in the ADR.
9. Add `unattended-upgrades` + sources profile to `sigmaos-base` meta-package (4.1–4.2).
10. Promote the Debian ISO from CI artifact to a signed Release (6.1) once 1.2 + 2.4 land — even before the installer, labelled "live only".

---

*Aligns with AGENTS.md. Companion plans: `SIGMAOS_READY_TO_USE_PLAN.md`
(general readiness), `SIGMAOS_DISTRIBUTION_GAP_PLAN.md` (Arch flagship vs
Debian/Manjaro/EndeavourOS process). This plan covers only the Debian
edition's gap to upstream Debian.*

---

## 13. Status update — 2026-12-20

Several Phase 0–3 items are now landed; the baseline table in §1 is
historical. Verified state:

- **Base pinned:** `trixie` + `snapshot.debian.org` pin via
  `SIGMAOS_DEBIAN_SNAPSHOT` (`iso/debian-live/auto/snapshot.env`,
  `20261220T000000Z`).
- **Installer:** d-i preseed path exists
  (`iso/debian-live/config/includes.installer/preseed.cfg`); QEMU e2e
  (`debian-installer-e2e`) validates unattended install — last run fixed
  `d-i passwd/root-login` owner fields; rerun in progress.
- **Release artifact:** `sigmaos-debian-rolling` GitHub release is live
  with split ISO parts + sha256 + manifest (built by
  `debian-live-build` with upload-retry fix, PR #7).
- **Reproducibility:** `SOURCE_DATE_EPOCH` pinned to HEAD commit time;
  squashfs timestamps clamped via mksquashfs wrapper (PR #8, #11) —
  double-build compare still being validated in CI.
- **Overlay repo:** `SigmaOS-pkgs-deb` scaffolding complete locally
  (reprepro `trixie-sigmaos`/`trixie-sigmaos-security` suites,
  metapackages, keyring build); GitHub repo creation pending
  (account rate limit). First real publish + GPG custody still open.
- **`.deb` parity:** ~66 component `build-deb.sh` scripts now emit
  lintian-clean debs (common-license copyright, stripped binaries,
  changelog fix in doctor/welcome).

Remaining gates (see `SigmaOS-ISO/STATUS.md` §Debian-edition readiness):
installer e2e green → overlay repo live → signing-key custody →
reproducibility green → BIOS boot coverage → apt upgrade path.

## 14. Status update — 2026-12-20 (docs & tooling sweep)

- **`SigmaOS-reprepro` is feature-complete for the publish path**:
  `includedeb`/`includedsc`/`includechanges`/`update`/`sign`, Packages/
  Sources/Contents/Release indices with checksums, index + Release
  by-hash, pdiffs, `conf/override`, GPG `InRelease`/`Release.gpg`.
  Remaining parity: `pull`, `VerifyRelease` on update, by-hash index
  negotiation. Candidate to replace system `reprepro` in
  `SigmaOS-pkgs-deb/scripts/publish-deb.sh`.
- **Fleet `.deb` QA gate**: `deb-lintian` CI job added to all 63
  component repos with `scripts/build-deb.sh`; `build-deb.sh` sweep
  landed `-Zxz`, Essential-dep pruning, `libc6` for Rust payloads,
  `gzip -9n` changelogs, `License-Reference:` copyrights, ELF strip.
  `sigmaos-reprepro` deb verified lintian-clean (rc=0).
- **Agent-facing docs rolled out fleet-wide**:
  - `STATUS.md` "Debian-track readiness" section in all 66
    `build-deb.sh` repos (open gates: signed publish, HTTPS hosting,
    installed-system verification, parity upkeep).
  - Same pointer in all 65 component `wiki/Home.md` files.
  - Full landing pages: `SigmaOS-meta`, `SigmaOS`, `SigmaOS-pkgs-deb`,
    `SigmaOS-reprepro`, `SigmaOS-dpkg`, `SigmaOS-apt-ftparchive` wikis;
    placeholder READMEs replaced with real docs in ~110 repos
    (registry/`COMPONENT.toml`/crate-doc sourced, verified against
    source). ~125 READMEs remain placeholder — no truthful description
    exists yet (mostly `emacs-*-theme-directory` stubs); needs
    per-component source review, not scripting.
  - `AI-AGENT-STATUS.md` regenerated fleet-wide (1,916 repos) — now
    reports live git state (unpushed commits, dirty trees, last commit).
- **Installer e2e**: run `50644254088` in progress (preseed now sets
  `cdrom-detect/retry=false` after the media-mount prompt fix).

Unchanged maintainer-gated items: release GPG keypair custody,
`SIGMAOS_DEB_REPO_URL`/HTTPS hosting, `SigmaOS-pkgs-deb` GitHub repo
creation + first signed publish, pushes to origin.

## 15. Status update — 2026-12-20 (installer e2e Phase A green; repro diagnostics v2)

- **Installer e2e Phase A completes unattended**: run `50654653098`
  went partitioning → package install → GRUB → "booting into your new
  system" → reboot with zero prompts. Fix chain: `-cdrom` media attach
  (PR #6), `d-i passwd/root-login`/`clock-setup/utc` owner syntax
  (PR #10), `grub-installer/bootdev` + `with_other_os` (CI-only preseed
  + kernel cmdline), install-complete detection via reboot/poweroff
  serial signals (PR #13). Phase B (installed-fs inspection) and
  Phase C (installed-system boot to login) are being validated on
  dispatch `50658259108`.
- **Reproducibility narrowed to 3 payload files**: ISO tree diff on run
  `50652625058` shows only `install/initrd.gz`,
  `install/gtk/initrd.gz`, `live/filesystem.squashfs` (+ derived
  md5/sha256 lists) differ after the squashfs exec-bit fix and the
  `gzip -n` host wrapper for live-build's `Repack_initrd`. The repro
  job now emits byte-offset `cmp`, decompressed cpio listing, and
  squashfs superblock/metadata diffs (`fe0a075`) — next failure will
  name the exact residual bytes.
- **Agent-facing docs**: `SigmaOS-ISO/wiki/Development.md` gained a
  "Debian track" section recording the preseed owner-syntax trap,
  grub bootdev strategy, serial completion signals, and SDE clamp
  points; `STATUS.md` readiness items refreshed (`b5f2dea`).

## 16. Status update — 2026-12-21 (installer e2e fully green; placeholder descriptions eliminated)

- **Installer e2e is green end-to-end**: run `50739144257` on `64aef86b`
  completed Phase A (unattended d-i install, zero prompts), Phase B
  (installed-filesystem verification — LVM activation, fs-type and
  subvolume-aware rootfs detection, separate `/boot` mount), and
  Phase C (installed system boots to login on serial). Follow-up fixes
  landed via PRs #13/#14 and `64aef86`. Confirmation run `50845221369` on main tip
  `b2e5f1a` also green — installer e2e fully verified on `main`.
- **Placeholder descriptions eliminated fleet-wide**: every
  `STATUS.md`, `COMPONENT.toml`, `README.md`, `wiki/Home.md`, and
  `wiki/*_Wiki.md` placeholder variant ("GitHub description is a
  placeholder…", "No GitHub description is set…", with/without trailing
  period) replaced with real descriptions sourced from `*_Wiki.md`,
  crate docs, README prose, or the `SigmaOS-meta` registry — with
  honest "(declared scaffold; see STATUS.md)" fallbacks where no
  truthful source exists. ~400 per-repo commits pushed.
- **ISO wiki Debian coverage completed**: `Updates-and-Rollback.md`
  and `Security.md` now document the trixie edition (unattended-upgrades,
  LVM/ext4 rollback story, signed `trixie-sigmaos` overlay trust).

## 17. Status update — 2026-12-22 (reproducibility VERIFIED byte-identical)

- **Reproducibility gate solved**: run `51010218156` built the Debian
  trixie ISO twice from the pinned snapshot and produced identical
  SHA-256 `da2239a327022bd9cc0925024b9b43fef13ddb4b86f447d2f6731d2f7cdf8c1d`.
  All three jobs green (build, reproducibility, publish-debian-release);
  `sigmaos-debian-rolling` release refreshed with the reproducible ISO.
- **Final root causes** (each found via the repro job's byte-level
  diagnostics): squashfs built *inside the chroot* so host `-ef` never
  applied — fixed via live-build's native `config/rootfs/excludes`
  (`pkgcache.bin`/`srcpkgcache.bin`); cpio listing identical but stream
  differed at inode fields — fixed with `cpio --reproducible` (normalizes
  st_ino/st_dev). Earlier chain: `cpio -i -m` + `touch -h -d @SDE` on all
  entries (directory mtimes reset on extraction), `gzip -n` wrapper for
  `Repack_initrd`, `-mkfs-time`/`-all-time` squashfs clamps, SDE pinned
  to HEAD commit time, `includes.installer` mtime clamp.
- **STATUS.md** updated (`2f75c7c`): readiness item 4 marked VERIFIED
  with the full fix chain recorded.
- **Remaining gates**: `SigmaOS-pkgs-deb` GitHub repo creation still
  rate-limited (all local tests pass — keyring/metapackage/suite/overlay/
  publish dry-run); first signed overlay publish; GPG custody
  (`SIGMAOS_GPG_KEY_FILE`); BIOS install coverage; upgrade path.

## 18. Status update — 2026-12-22 (overlay repo LIVE on GitHub Pages)

- **First real publish done (unsigned dev):** `SigmaOS-pkgs-deb` run
  `51041204229` built all component + suite debs, ran reprepro, and
  deployed `repo/` to GitHub Pages. Live URL:
  `https://aaryansinghchauhan09.github.io/SigmaOS-pkgs-deb/` serving
  `trixie-sigmaos` with 6 packages (sigmaos-base, -desktop-xfce,
  -changelog, -doctor, -welcome, -live-credentials).
- **End-to-end verified:** clean `debian:trixie` container ran
  `apt-get update` + `apt-cache policy` against the Pages URL —
  candidates resolve correctly.
- **Bugs fixed en route:** `UtbComponents` unsupported by stock reprepro
  (dropped from distributions.in); wrong deploy-pages SHA corrected.
- **ISO side wired:** `SIGMAOS_DEB_REPO_URL` repo variable set to the
  Pages URL; `debian-live-build.yml` forwards it +
  `SIGMAOS_ARCHIVE_KEYRING_B64` secret into the docker build
  (`5efd329`). Overlay activates automatically once the keyring secret
  exists.
- **Remaining (user key custody):** generate offline master + CI signing
  subkey; set `SIGMAOS_DEB_SIGN_KEY` + `SIGMAOS_ARCHIVE_PUBKEY` on
  SigmaOS-pkgs-deb, `SIGMAOS_ARCHIVE_KEYRING_B64` + `SIGMAOS_GPG_KEY_FILE`
  on SigmaOS-ISO; re-run publish + ISO build for signed repo + signed ISO.

## 19. Status update — 2026-12-22 (signed-publish pipeline + UEFI e2e)

- **Signed publish is now possible:** `publish-repo.yml` gained an
  optional `SIGMAOS_DEB_GPG_KEY` secret (base64 armored secret key)
  imported into an ephemeral `GNUPGHOME` before reprepro runs
  (`0b45b67`). Also fixed a `PAGES_URL` typo (missing 'a') that would
  have embedded a dead repo URL in the keyring deb.
- **Maintainer runbook written** (`SigmaOS-pkgs-deb/wiki/pkgs-deb_Wiki.md`
  "Maintainer runbook: signing keys & secrets"): offline certify-only
  master → passphrase-less RSA-4096 signing subkey → exact export
  commands for all five secrets across both repos.
- **UEFI installer e2e implemented:** `debian-installer-e2e.yml`
  `firmware=uefi` extracts the ISO, patches the on-medium split GRUB
  config (`install_start.cfg` linux line gets CI preseed before ` --- `;
  `grub.cfg` gets serial console + `set default=N` where N is computed
  recursively through `source` lines), rebuilds via `xorriso
  -boot_image any replay -map`, and runs Phase A/B/C under OVMF.
- **UEFI bugs fixed pre-validation** (`602a2af`): single-level menuentry
  count could pick the wrong default when live entries live in a sourced
  file; Phase C reset OVMF_VARS to pristine, discarding the efibootmgr
  entry d-i's grub-efi wrote in Phase A (no EFI/BOOT fallback exists).
- **In flight:** UEFI e2e validation run `51111833713`.
- **Remaining:** maintainer executes the key-custody runbook (only
  user-blocked item left); BIOS weekly e2e stays green; upgrade-path
  documentation once overlay signing lands.

## 20. Status update — 2026-12-23 (UEFI installer e2e GREEN)

- **UEFI path verified end-to-end:** run `51259805934` passed Phase A
  (unattended d-i install under OVMF on the patched ISO), Phase B
  (installed filesystem: Debian userland, sigmaos user, kernel, dpkg
  DB, trixie sources), and Phase C (installed system boots to serial
  login under OVMF). Both BIOS and UEFI firmware coverage now exist.
- **Final fixes that got it green** (`39b6383`): `set timeout=10`
  injection (config.cfg sets no timeout — GRUB parked at the menu
  forever in run `51111833713`) + patch every `linux` line in every
  `install_start*.cfg` (gui variant has two entries). Earlier fixes:
  recursive `default=` index through `source` lines (`602a2af`), OVMF
  vars reuse in Phase C so the efibootmgr entry survives.
- **STATUS.md** updated: readiness item 1 now records both firmware
  paths green; item 5 marked verified.
- **Remaining gates:** maintainer GPG key custody (runbook in
  `SigmaOS-pkgs-deb/wiki/pkgs-deb_Wiki.md`) → signed overlay publish +
  signed ISO + keyring-activated overlay in the image; upgrade-path
  documentation; optional aarch64 coverage.

## 21. Final validation sweep — 2026-12-23

- **Firmware matrix validated**: dispatch `51264858658` ran both
  `debian-installer-e2e (bios)` and `(uefi)` legs green in one run —
  the `firmwares` JSON matrix input is proven for scheduled coverage.
  `STATUS.md` item 5 updated (`c3528e9`).
- **SigmaOS.wiki synced**: `SIGMAOS_DEBIAN_GAP_PLAN.md` copy refreshed
  to §20, `Debian-Edition-Parity-Checklist.md` rows updated to verified
  state (repro ✅, UEFI+BIOS ✅, overlay published 🔶, sigmaos tools ✅),
  `Coming-From-Debian.md` corrected (overlay is published; signed
  pending key custody). Commits `240e653`, `3ae5799`.
- **Fleet wiki `debian.md` rewritten** (`sigmaos-work/wiki/debian.md`)
  from aspirational persona notes to verified state: reproducible ISO,
  d-i preseed e2e (BIOS+UEFI), trixie-sigmaos overlay on Pages, systemd
  default, honest snapshot gap.
- **Remaining gates (all maintainer-blocked)**: GPG/archive signing
  secrets per `SigmaOS-pkgs-deb/wiki/pkgs-deb_Wiki.md` runbook, then
  signed publish + ISO rebuild with keyring, then upgrade-path docs.
