---
name: fleet-hygiene
description: Audit and clean the SigmaOS-* fleet — registry truth, dead code, committed artifacts, unpushed work. Inspired by Debian archive maintenance and BSD ports MOVED/portlint sweeps.
---

# Fleet Hygiene

Use for periodic fleet-wide audits: finding dead commands, committed binaries, stale references, registry drift, unpushed commits, or deciding what to consolidate. Modeled on Debian's archive maintenance (bucket brigade, REMOVE bugs), BSD ports' `MOVED`/`portlint` sweeps, and Arch's repo-cleanup passes.

## The distro pattern being copied

| Distro practice | SigmaOS equivalent |
|---|---|
| Debian archive REMOVE bugs: packages leaving the archive with notice | repo archival is reversible-preferred: archive, don't delete; verify uniqueness first |
| `MOVED` file: every rename has a recorded old→new path | registry history + `SIGMAOS_FORK.md` record renames; never silent moves |
| `portlint`: mechanical checks every port must pass | the scan checklist below — run fleet-wide, fix per-repo |
| Debian `lintian` archive-wide: same policy everywhere | `sigmaos-principles` rules apply identically to every repo |
| Bucket brigade: one team owns the transition | one commit per repo per concern; uniform commit style across the fleet |
| Debian `debian/watch` mass-bump days | coordinated sweeps (e.g., SHA-pinning, rebrand passes) with per-repo commits |

## Standard sweeps (run in this order)

1. **Git state.** Every repo: clean worktree, `main` only, no unpushed commits (`git status`, `git log @{u}..HEAD`). Push stranded work; investigate dirty trees before touching them — a peer session may be mid-task.
2. **Registry truth.** `make verify` in `SigmaOS/` — registry parses, no dupes, `COMPONENT.toml` coverage, origin URLs match registry, no phantom entries.
3. **Dead commands.** Scan for launchers exec'ing paths that don't exist (`$ROOT_DIR/scripts/*`, `$SCRIPT_DIR/*` targets), commands referenced by menus/dispatchers but absent, `.desktop` `Exec=`/`Icon=` pointing at unshipped names.
4. **Committed artifacts.** ELF/binaries, `__pycache__`, build outputs, `.pyc`, large blobs tracked in git — should be gitignored, not committed.
5. **Branding residue.** `omarchy`/`omacom` references that are NOT intentional (live upstream infra, upstream attribution, wire-contract names, archive/legacy dirs). Classify before editing — see `upstream-watch`.
6. **Manifest honesty.** `COMPONENT.toml [maturity]` status vs reality; `provides`/`depends_on` vs actual interfaces; stale `next_milestone`.
7. **Workflow integrity.** CI YAML parses; action SHAs pinned; fetch URLs resolve (the `pkgbuilds/` 404 class of bug); secrets never in workflows.

## Sweep discipline

- **One concern per commit, one repo per commit.** Never batch unrelated repos into one commit; never mix a branding fix with a functional fix in the same commit.
- **Verify before mass-editing.** Sample-check each repo class before scripting a sweep; a pattern that fits 95% may be intentional in the other 5%.
- **Peer-session awareness.** Multiple agents may work the fleet concurrently. Re-check `git status` immediately before committing; use pathspec-limited commits (`git commit -- <path>`) so staged work from others isn't swept in; expect push races and retry/fetch rather than force.
- **Log everything.** Keep a sweep log (OK/FAIL per repo); failures get investigated, not silently skipped.
- **Version work transparently** — push after review when requested or when the agreed delivery process calls for it.

## Consolidation rules (archive, don't delete)

- Verify each group isn't unique work before archiving (compare `src/`, tests, docs — byte-identical clones with only branding diffs are safe; divergent implementations are not).
- `provides` capability collisions are legitimate when they name real alternate implementations; duplicates of the SAME implementation are not.
- Remote archival is reversible-preferred; local checkouts can be removed after remote archive is confirmed.
- Record the consolidation decision (which kept, which archived, why) in the connector's `CONSOLIDATION.toml` or wiki.

## Anti-patterns

- Deleting repos instead of archiving
- "Fixing" intentional upstream references (infra URLs, attribution, wire contracts)
- Mass sed sweeps without per-class verification
- Committing over a dirty worktree or another agent's staged changes
- Leaving the sweep log unreviewed — every FAIL needs an explanation

## Sweep log

### 2026-12-26 — registry dedupe, origin canonicalization, manifest fixes

- **Registry truth:** removed 7 double-appended `[[component]]` entries from `SigmaOS-meta/COMPONENTS.toml` (`SigmaOS-allocators`, `SigmaOS-binutils`, `SigmaOS-ethernet`, `SigmaOS-graphing-calculator`, `SigmaOS-load-balancer`, `SigmaOS-qos`, `SigmaOS-state-of-components`). Kept the richer earlier entries and ported missing `provides` (`allocators`, `load-balancer`). Registry: 4,375 entries, 0 duplicates; `make verify` 29 pass / 1 expected warn.
- **Origin canonicalization:** 9 local checkouts pointed at non-`SigmaOS-*` or non-existent remotes. `AaryanSinghChauhan09/inittab` renamed to `SigmaOS-inittab` on GitHub; the other 8 origins repointed to canonical `SigmaOS-*` URLs locally — GitHub repo creation still pending (`createRepository` rate limit, retry via `scripts/fleet_push_pending.sh`).
- **Cargo manifest fixes:** `SigmaOps-{tdd,pipeline,infrastructure,fluentd}` had hyphenated `[lib] name` values Cargo rejects; lib targets renamed to snake_case (package names unchanged). `cargo test` green in all four.
- **Reproducible builds:** committed `Cargo.lock` in `SigmaOS-btrfs` and `SigmaOps-devops`; marked `SigmaOS-unattended-upgrades/cron/sigmaos-unattended-upgrades` executable.
- **Skill coverage:** `generate_fleet_skills.py` run fleet-wide — 227/227 skills present/preserved; added missing Debian-parity/testing/docs skill directives to `AGENTS.md` in `SigmaOS-{mintbackup,mintsources,mintupdate}`.
- **Portlint sweep:** 825 shell scripts `bash -n` clean; workflow `uses:` SHA-pinning clean fleet-wide (single audit hit was a grep pattern inside a `run:` block, not a real reference); all `Cargo.toml` carry GPL-3.0 license + description.

### 2026-12-26 (2) — per-repo skill regeneration & audit tooling fix

- **`generate_repo_skills.py` fix (`SigmaOS` connector):** status section of generated `SKILL.md` files always rendered "Not recorded" because `read_status` only understood legacy STATUS.md labels. Now falls back to `COMPONENT.toml [maturity]` (`status`/`test_evidence`/`next_milestone`), handles string-form maturity, and auto-detects `.github/workflows` files.
- **Thin-skill replacement:** 13 repos carried a generic 10-line `component-maintenance` stub skill. Replaced with generated domain skills (`sigmaos-<kebab>-maintenance`, incl. competitor gap matrix + verification gate) in both `.agents/skills/` and `skills/`: `SigmaOS-{calamares,debian-installer,devscripts,dpkg-dev,hidpi-daemon,live-build,mintinstall,mx-tools,nvidia-settings,popsicle,repoman,unattended-upgrades,lxc}`. `SigmaOS-unattended-upgrades` kept its curated skill (generator overwrite reverted — curated content was richer).
- **`audit_workflow_pinning.sh` fix:** `uses:`-shaped text inside `run:` blocks produced a false positive; refs now must match `owner/repo@ref` before SHA checks. Fleet-wide result: **0 unpinned uses** (true clean).
- **`make debian-audit`:** 206/206 Debian-parity components compliant.
- **Publish backlog grew:** `SigmaOS-{calamares,hidpi-daemon,mx-tools,nvidia-settings,popsicle,repoman}` have no GitHub remote yet (repo creation still rate-limited); local commits queued for `fleet_push_pending.sh`.

### 2026-12-26 (3) — --json CLI parity sweep + fleet shellcheck gate

- **`--json` parity (Debian `--json`/machine-readable convention):** added to query-style CLIs across 6 repos — `SigmaOS-cron` (list/system-list), `SigmaOS-timeshift` (list), `SigmaOS-doctor` (full diagnostic document), `SigmaOS-debtap` (analyze/orphans/circular), `SigmaOS-grub-configurator` (list), `SigmaOS-lightdm` (status/sessions), and `SigmaOS-system-tools` (version, theme-current, theme-bg-current, font-current, weather-location, network status + wifi list, agent list/default, default-terminal get/list, default-editor get/list, default-browser). nmcli terse-mode parsing is escape-aware (`:` → `\:` inside values).
- **Latent crash bugs found & fixed (all aborted under `set -e`):**
  - `SigmaOS-debtap`: `get_deps`/`get_reverse_deps` returned non-zero on empty dep lists → `analyze` died on leaf packages.
  - `SigmaOS-system-tools/sigmaos-default-browser`: top-level `local browser` → exit 1 on every run (tool was fully broken).
  - `SigmaOS-system-tools/sigmaos-weather-location`: same top-level `local` bug in `--set`; also JSON-escaped city/coords writes.
  - `SigmaOS-system-tools/sigmaos-crash-diagnostics`: top-level `local` in `send-to-agent` + unbound `SCRIPT_DIR` under `set -u`.
  - `sigmaos-agent default --json`: flag was parsed as positional arg and would overwrite the saved default-agent state (ordering bug, caught in verification).
- **New fleet gate:** `SigmaOS-meta/scripts/fleet_shellcheck.sh` + `make fleet-shellcheck` — `shellcheck -S error` over all `SigmaOS-*`/`SigmaOps-*` checkouts (609 scripts clean). Excludes SC1072/1073 (parser limits), SC2148/SC1113 (sourced helper libs legitimately lack shebangs), archive/wiki/bak trees. This is the lintian-style correctness gate; run before fleet-wide pushes.
- **Deliberately skipped:** daemons/mutating/interactive tools (power-manager, reminderd, theme-system, keybinds, installer-tui) and CI-internal emitters (`SigmaOS-pkgs` `RETIRE_*` for `$GITHUB_ENV`) — `--json` doesn't fit non-query interfaces.

### 2026-12-26 (4) — tools-sigmaos.sh canonical sync + warning-level lint sweep

- **`tools-sigmaos.sh` normalization:** 49 repos carried stale variants — 30 on the scaffold-era script (with a shellcheck SC2010 `ls|grep` finding) and 19 on the `#!/bin/sh` "v2.1" helper. All synced to the canonical fleet interconnect (`SigmaOS-meta/tools-sigmaos.sh`, already used by 120 repos; functionally identical `deps_list`, adds `2>/dev/null` on metadata calls). **169/197 local checkouts now byte-identical**; the ~28 remaining unique copies are legitimate per-repo customizations. CI only `bash -n`s the file, so the sync is interface-safe.
- **Warning-severity shellcheck census (`-S warning`, fleet-wide):** 218×SC2034 (unused vars, cosmetic), 150×SC1007 (shebang style), 45×SC2155, 37×SC2154 (**all false positives** — SigmaOS-pkgs `test.sh` files `source` PKGBUILD so vars are assigned across files), 33×SC2046, 31×SC2010 (the tools-sigmaos.sh `ls|grep`, now resolved fleet-wide), plus singles. Fixed the real ones in `SigmaOS-system-tools`: SC2076 regex-vs-glob in `installer-tui` active-disk guard, SC2046 word-splitting in `pkgmgr` orphan removal (→ `mapfile`), SC2155 in `theme-bg-switcher`.
- **ISO shipped copies noted:** `SigmaOS-ISO` vendors `sigmaos-{doctor,debtap,timeshift,...}` under `iso/*/usr/local/bin/` — these mirror component tools and carry the same pre-fix warnings; they should be re-synced from component repos on the next ISO build (tracked as follow-up, not edited here since they're generated/shipped artifacts).

### 2026-12-26 (5) — canonical tools-sigmaos.sh SC1007 fix fleet-wide + ISO lint cleanup

- **SC1007 fix propagated:** `CDPATH=` → `CDPATH=''` in canonical `tools-sigmaos.sh` (silences a shellcheck false positive on the env-prefix assignment); resynced all **169 byte-identical copies** — every `SigmaOS-*`/`SigmaOps-*` checkout now carries `85ceb94`.
- **SC2155 sweep:** declare/assign splits in `SigmaOS-timeshift`, `SigmaOS-meta/scripts/{sigma_merge_all_prs_gh,sigma_delete_merged_branches}.sh`, and 12 ISO-shipped tools (`paclist, snapshot, pacdiff, downgrade, aurutils, pkgstats, arch-update, menu, makepkg, update, pacman-key, paccache`).
- **Word-splitting fixes (SC2046/SC2206):** `mapfile`/`read -ra` in `sigmaos-pkgmgr` (earlier), ISO `paclist`, `paccache`, `pkgstats`.
- **Skill update:** `sigmaos-bash-tool` verify section now points at `make fleet-shellcheck`.
- **Remaining warning census (informational):** ~218×SC2034 unused vars (cosmetic), SC2154 all false positives (PKGBUILD-sourced vars), SC1090/SC2178/SC2115/SC3028/SC2128/SC2053 singles — no action needed.

### 2026-12-27 — residual warning-severity cleanup + push backlog update

- **`SigmaOS-meta/scripts/sigma_hub.sh`:** renamed scalar `failed` counters to `nfailed` in `cmd_sync`/`cmd_batch` (SC2178/SC2128 — collided with `cmd_test`'s `failed[]` array); removed unreachable `--cat) OPT_CAT` case arm shadowed by `--category|--cat` (SC2221/SC2222 — `--category` already feeds `OPT_CAT` via the create fallback); quoted empty color-var assigns in `scripts/lib/component.sh` (SC1007).
- **`SigmaOS-ISO` shipped tools:** `sigmaos-aurutils`/`sigmaos-makepkg` `rm -rf` paths now `${VAR:?}`-guarded (SC2115); `sigmaos-live-password` (debian-live package + chroot copies) uses `od/urandom` suffix instead of bash-only `$RANDOM` under `#!/bin/sh` (SC3028); `sigmaos-pkgfile` dead `-b/-s/--repo` flags and unreachable re-parse removed (flags could never filter — local DB only indexes installed files; SC2034), intentional-glob SC2053 documented, bare `>` truncate → `: >` (SC2188).
- **`SigmaOS-ISO` build scripts:** `build-iso-helper.sh` captures script args for the sudo hint (SC2120), `grep|wc -l` → `awk` count (SC2126); `build_debian_live.sh` single-item `for` loop → direct check (SC2043); `qemu_firmware_boot.sh` `-drive` commas documented (SC2054).
- **`SigmaOS-dpkg-parsechangelog/tools-sigmaos.sh`:** `CDPATH=''` (SC1007) on a per-repo variant copy.
- **Warning census now:** SC2034 unused vars (cosmetic) + SC2154/SC1090/SC2148/SC1113/SC1072-73 (documented false positives / sourced-lib parser limits) only — all actionable classes cleared.
- **Push backlog:** `fleet_push_pending.sh` re-run — still `createRepository` rate-limited, now **14 repos** pending GitHub creation (calamares, cli-router, hidpi-daemon, job-control, kernel-call, kernel-headers, kernel-module, mx-tools, network-setup, nvidia-settings, pacman-alternatives, popsicle, repoman, waybar-themes). Remotes already canonical; they push automatically once creation succeeds.

### 2026-12-27 (2) — registry rename reconciliation + scaffold-stub elimination

- **`SigmaOS-kernel-arch` → `SigmaOS-kernel-vanilla`:** local checkout dir renamed to match the rebranded component (commit 2573039); GitHub repo `SigmaOS-kernel-arch` redirects to `SigmaOS-kernel-vanilla`. All four registry copies updated in place: `COMPONENTS-ACTIVE.toml` (meta + connector) entry renamed with correct repo URL; `COMPONENTS.toml` (both) kernel-arch entry marked `status="archived"`, `archived=true`, `consolidated_into="SigmaOS-kernel-vanilla"` per the consolidated-entry schema. `sigma_hub.sh list` now resolves the component to a clean local checkout. Registry validator: 4,375 components, 0 errors.
- **`SigmaOS-kernel-mint`: real implementation** — was a scaffold placeholder with an orphaned `tests/cli.rs` expecting `CARGO_BIN_EXE_sigmaos-kernel-mint` and no `Cargo.toml`. Ported the sibling kernel-{debian,ubuntu} profile pattern: `src/{lib,profile,main}.rs` + `Cargo.toml` (Mint tracks the Ubuntu kernel archive → `linux-image-generic` package set, initramfs-tools modules, `ro`-default cmdline, ordered install plan) + `params|plan|modules|conf|packages|meta|demo` CLI. 9 tests green, clippy `-D warnings` + fmt clean. Manifest `language` shell→rust; README/AGENTS.md corrected.
- **`SigmaOS-kernel-vanilla`: real implementation** — replaced the trivial `State` stub `main.rs` with the same profile pattern on the pacman/mkinitcpio stack (`linux`/`linux-firmware`/`mkinitcpio`/`grub` packages, `HOOKS=` rendering, `rw`-default cmdline matching shipped `kernel.params`). 9 tests green.
- **Scaffold `State` stub removal:** deleted dead `src/main.rs` stubs from `SigmaOS-debconf` (real impl in `src/lib.rs` + 10 `src/bin/*` debconf tools, 21 test suites), `SigmaOS-ISO` (real impl in `iso/`+`installer/` module tree), `SigmaOS-live-iso` (real `Plan` API in lib). All `cargo build`+`test` verified green post-removal.
- **AGENTS.md truthfulness sweep:** fixed stale "implementation pending"/`true` build sections in `SigmaOS-udev` (was marked placeholder but has full uevent/rules-engine implementation, 5 tests), `SigmaOS-doctor` (real `sigmaos-doctor` script + smoke tests). `cargo fmt --check` fleet sweep: only the 4 archived `SigmaOps-*` repos drift (frozen, intentionally untouched).
- **Hygiene census:** 0 dirty worktrees fleet-wide (except known `SigmaOS-ISO.out.bak`), 0 manifest/dir name mismatches, all origins canonical, all `Cargo.toml` crates now have `Cargo.lock` committed (6 added: grub-configurator, init-openrc, init-runit, kernel-vanilla, lightdm, kernel-mint; apt-listbugs intentionally gitignores its lock).

### 2026-12-27 (3) — push backlog partially cleared

- `fleet_push_pending.sh` re-run after the `createRepository` rate-limit window partially reset: **4 repos created and pushed** — `SigmaOS-cli-router`, `SigmaOS-hidpi-daemon`, `SigmaOS-job-control`, `SigmaOS-kernel-call`. Remaining **10 pending**: calamares, kernel-headers, kernel-module, mx-tools, network-setup, nvidia-settings, pacman-alternatives, popsicle, repoman, waybar-themes. Script is idempotent; re-run clears the rest as the limit resets.

### 2026-12-27 (4) — README See Also sweep + ISO vendored-tool drift audit

- **README `## See Also` sweep:** 103 repos updated — 57 stub/regenerable READMEs refreshed via `SigmaOS-meta/scripts/generate_readme.py` (safe: only rewrites generated/stub files), and 46 hand-written READMEs missing the contract-required See Also section got the standard fleet-links block (+ `## Depends on` derived from `COMPONENT.toml` where resolvable). All committed and pushed (`git push -u origin HEAD` — several repos lacked upstream tracking config, which is why the first pass reported failures).
- **ISO vendored-tool drift audit:** diffed every `sigmaos-*` under `iso/*/usr/local/bin/` against component repos. Resolved: `sigmaos-welcome` archiso variant was stale — ported repo improvements (`set -u`, arg validation, xfce4-terminal) while keeping the archiso-specific liveuser-password reveal. Confirmed intentional (not drift): `sigmaos-theme`/`sigmaos-theme-picker` (live-ISO simplified variant the picker depends on), `sigmaos-update` (self-contained ISO variant), `sigmaos-grub` (compiled binary vs script), `sigmaos-snapshot` (richer btrfs tool, name collision with init-openrc's openrc script).
- **Fleet state:** 0 dirty worktrees; only known-unpushed set remains (10 repos awaiting `gh repo create` + 5 archived SigmaOps).

### 2026-12-27 (5) — push backlog: 8 of 14 cleared

- `fleet_push_pending.sh` run twice more: created+pushed `SigmaOS-pacman-alternatives`, `SigmaOS-popsicle`, `SigmaOS-repoman`, `SigmaOS-waybar-themes` (joining cli-router, hidpi-daemon, job-control, kernel-call). Component wiki pages regenerated with the fresh published list — all now show live repo links.
- **6 remaining pending:** calamares, kernel-headers, kernel-module, mx-tools, network-setup, nvidia-settings. GitHub now returns a *secondary* content-creation rate limit (HTTP 403) — needs a longer cooldown; `fleet_push_pending.sh` remains the retry path.
- **Verification spot-checks:** `make debian-audit` 206/206 compliant; `cargo test --offline` green on inittab/cron/timeshift/qos; every `Cargo.toml` has license+description; every repo has LICENSE; every shell-tool repo has `tests/`; no `todo!()`/`unimplemented!()` in any `src/`.
