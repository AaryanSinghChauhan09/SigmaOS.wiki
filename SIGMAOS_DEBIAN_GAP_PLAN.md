# SigmaOS Debian Edition — Gap-Closing Plan

> **Scope:** LMDE-style Debian trixie edition — live image, d-i preseed
> installer, signed `trixie-sigmaos` apt overlay, first-boot tooling.
> **Companion docs:** `Debian-Edition-Parity-Checklist`,
> `Debian-Edition-And-Packaging-Guide`, `Coming-From-Debian`,
> `Debian-Trixie-Parity`, `Fleet-Status` (audit snapshots).
> **Status:** In progress — see §13 for the verified current state.

**Model:** Debian's release discipline + Mint/LMDE's curated, ready-to-use
desktop experience, on the SigmaOS component fleet.

---

## Phase 1 — Base image & reproducibility

- [x] `trixie` codename pin + `snapshot.debian.org` snapshot pin
- [x] live-build profile under `SigmaOS-ISO/iso/debian-live/` (XFCE task,
      hybrid BIOS+UEFI ISO, `auto/config`)
- [x] `--validate-only` profile check in CI (71 packages)
- [x] `workflow_dispatch` reproducibility job: double clean build →
      SHA-256 compare + manifest diff
- [x] `SOURCE_DATE_EPOCH` pinned; gzip header time normalized in repacked
      initrds; squashfs timestamps clamped; chroot `mksquashfs` wrapper
      executable fix
- [x] Ephemeral live credentials: per-boot random `liveuser` password in
      volatile `/run`, never baked into the image; SSH password auth off;
      live account not copied to installed systems

## Phase 2 — SigmaOS apt overlay (`SigmaOS-pkgs-deb`)

- [x] reprepro `trixie-sigmaos` + `trixie-sigmaos-security` suites
      (`repo/conf/distributions.in`, amd64/arm64)
- [x] `publish-deb.sh` — `dpkg-deb` validation, `SignWith:` from
      `SIGMAOS_DEB_SIGN_KEY`, `sigmaos-reprepro` preferred with reprepro
      fallback
- [x] `build-keyring-deb.sh` — `sigmaos-archive-keyring` `.deb` with
      `signed-by` sources.list entry
- [x] `build-metapackage.sh` + `build-suite-debs.sh` —
      `sigmaos-base`, `sigmaos-desktop-xfce` composition packages
- [x] Component `.deb`s: `sigmaos-changelog`, `sigmaos-doctor`,
      `sigmaos-welcome`, `sigmaos-live-credentials`
- [x] lintian CI gate on `build-deb.sh` outputs
- [ ] GitHub repo creation/publish pipeline for the overlay itself
      (reprepro repo hosting + HTTPS endpoint behind `SIGMAOS_DEB_REPO_URL`)
- [ ] GPG release-key custody documented; reproducible double-build
      SHA-256 match published per release

## Phase 3 — Installer

- [x] d-i preseed at
      `iso/debian-live/config/includes.installer/preseed.cfg`:
      unattended guided LVM, trixie mirror + non-free-firmware,
      xfce-desktop task, `sigmaos` user (interactive password — liveuser
      creds never copied), root locked
- [x] Preseed owner-field fix (`d-i passwd/root-login`,
      `d-i clock-setup/utc`) — e2e run 50623147298 root-caused the
      `[!!] Set up users and passwords` stall to malformed lines
- [x] `sigmaos-debian-extras.service` — installs `sigmaos-base` on first
      boot once the overlay source exists
- [x] `scripts/ci/qemu_debian_install_e2e.sh` — 3-phase QEMU test:
      d-i install → disk mount verify → SeaBIOS installed-system boot;
      CI-only preseed adds throwaway password (shipped preseed stays
      credential-free); `cdrom-detect/retry=false` unsticks the
      media-mount prompt
- [ ] **Installer e2e green on `main`** — preseed fix merged; awaiting
      rebuilt ISO + e2e re-run (watcher auto-dispatches on green build)
- [ ] BIOS install path QEMU verification (`SIGMAOS_FIRMWARE`, GPT BIOS
      boot partition, GRUB BIOS/UEFI mode)
- [ ] Calamares Path A spike (alternative graphical installer)
- [ ] Interactive installer polish: disk/encryption/desktop pickers
      (Mint/Calamares-style UX) on top of the preseed schema modeled by
      `SigmaOS-live-installer`

## Phase 4 — Security & updates

- [x] `trixie-sigmaos-security` origin whitelisted in
      `unattended-upgrades`; auto-reboot off; `needrestart` +
      `apt-listchanges` in the install
- [x] `sigmaos-changelog render-debian` emits `dpkg-parsechangelog`-valid
      stanzas + autopkgtest smoke
- [x] `SECURITY.md` covers Debian scope/channels
- [ ] Point-release/snapshot pinning story documented for end users
      (Debian point-release cadence equivalent)
- [ ] Signed `InRelease` verified end-to-end by `apt` against the live
      overlay (keyring deb → sources.list `signed-by` → `apt update`)

## Phase 5 — Desktop & first boot

- [x] XFCE desktop task in preseed; `sigmaos-doctor` + `sigmaos-welcome`
      shipped as `.deb`s in `includes.chroot`
- [x] doctor gained Wi-Fi/print-queue/suspend probes
- [ ] Mint-style Update Manager / Software Sources GUI equivalents
      (apt frontend + sources editor components)
- [ ] Timeshift-style snapshot/rollback scheduling on the Debian track
      (Btrfs hook exists on Arch track; Debian filesystem story TBD)
- [ ] Driver management story (firmware-linux-nonfree baseline; optional
      `sigmaos-driver-manager`)

## Phase 6 — Docs & release engineering

- [x] `Debian-Edition-Parity-Checklist.md` + `Coming-From-Debian.md`
      wiki pages published
- [x] `publish-debian-release` CI: GPG-signs ISO (`SIGMAOS_GPG_KEY_FILE`),
      publishes rolling `sigmaos-debian-rolling` with split `*.part*`
      assets + sha256 + build manifest
- [x] Per-component "Debian-track readiness" sections in `STATUS.md`
      across `build-deb.sh` components
- [x] `make debian-audit` — 170/170 checks
- [ ] Per-repo `.wiki.git` materialization (requires one web-UI Wiki-tab
      visit per repo — maintainer-gated; `sync-wiki.yml` now skips
      gracefully until then)
- [ ] Secure Boot signing chain for the Debian ISO (shim + signed
      kernel/initrd/grub) — signed-ISO variant exists on Arch track

---

## 13. Verified current state (2026-12-20)

| Gate | State | Evidence |
|------|-------|----------|
| trixie snapshot pin | ✅ | `iso/debian-live/auto/config` + `snapshot.env` |
| Live ISO build | ✅ | `build-debian-live` green; `sigmaos-debian-rolling` release has split ISO + sha256 + manifest assets |
| Reproducibility | ✅ fixes landed | SOURCE_DATE_EPOCH pin (#8), gzip header normalize, squashfs clamp, mksquashfs exec — awaiting double-build SHA match on latest main |
| d-i preseed | ✅ syntax fixed | owner fields corrected (#10); credential-free shipped file + CI-only password in e2e |
| Installer e2e | 🔄 pending | run 50623147298 diagnosed (user-setup stall → preseed fix); re-run dispatched automatically after next green ISO build |
| Overlay repo | 🔄 tooling done | reprepro suites + metapackages + keyring tested; live HTTPS endpoint + GPG custody pending |
| `.deb` parity | 🔄 partial | changelog/doctor/welcome/live-credentials lintian-clean; fleet sweep ongoing |
| Upgrade path | ⬜ | point-release story not yet documented |
| Secure Boot (Debian ISO) | ⬜ | Arch track has signed variant; Debian chain pending |
| NVIDIA/hardware enablement | ⬜ | experimental, no CI evidence yet |

**Immediate next actions (agent guide):**

1. Watch `debian-installer-e2e` on the first green `debian-live-build`
   containing commit `562f786` (preseed fix); if it fails, pull the
   serial artifact and check which d-i step stalls next.
2. When e2e is green: dispatch `installer-e2e.yml` full-install
   validation, then update the parity checklist + this file's §13.
3. Stand up the `trixie-sigmaos` HTTPS endpoint (`SIGMAOS_DEB_REPO_URL`)
   so `sigmaos-debian-extras.service` and future ISO builds pick up
   `sigmaos-base` automatically.
4. Document the point-release/upgrade path (Debian `deb.debian.org`
   snapshot cadence vs. rolling `sigmaos-debian-rolling`).
