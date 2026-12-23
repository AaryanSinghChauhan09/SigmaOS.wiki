# SigmaOS Fleet Status

## Audit snapshot: 2026-12-20 (late — honesty & casing pass)

Final content-truth sweep on the `Components/` API-notes section and consolidated-component pages:

- **Consolidation notices**: 257 umbrella + 128 staging flat/sub-wiki pages that still claimed "scope remains unclassified" now state the truthful registry fact — "Consolidated into `<target>`" — with a working link to the successor's `Component-*` page.
- **Generator casing fix** (`SigmaOS-meta`): `generate_component_wiki.py` now emits "Wiki pages" links using the on-disk filename casing (e.g. `SigmaOS-bootloader`), so generated links resolve on case-sensitive checkouts; both wikis regenerated (4,339 pages each).
- **Fabricated API surfaces eliminated**: audited all 2,081 `Components/` pages — ~900 verified against local `src/**/*.rs`, and ~1,160 invented Rust-style listings for components with no published source were replaced with explicit availability notes. Real APIs were extracted live where possible: `GTK-plus` (GitHub `gh api`) and `tte-go` (86 types + 129 funcs from Go source); `m1n1` annotated as C/assembly.
- **Link integrity re-verified**: zero dead internal links in both wikis after all passes.
- **Registry gap closed**: 11 live components (coreutils ports `pathchk`/`nproc`/`uname`/`pwd`/`sleep`/`basenc`/`chfn`/`runcon`/`stdbuf`/`base32` + `kernel-arch`) added to both `COMPONENTS.toml` files; registry now 4,076 connector / 4,339 generated pages.
- **Remaining**: ~2,385 registry entries have no GitHub repo or local checkout (planned/scaffold fleet) — their pages are honest stubs; ~20 `Doc-*` pages are 2–4 line specification stubs pending real content; `docs/imported/` archive and per-repo `.wiki.git` init remain maintainer-gated.

## Audit snapshot: 2026-12-20 (evening — content truth pass)

Deep content-truth pass on both wikis after the earlier structural cleanup:

- **Description backfill**: 280 registry entries gained real descriptions — 142 from component `COMPONENT.toml`/READMEs, 103 synced from live GitHub repo descriptions, 35 derived from repo READMEs via `gh api`. Both `COMPONENTS.toml` registries updated by name only (documented in `SigmaOS-meta/AGENTS.md` that the two files must not be cross-copied — meta's is the richer wiki-generation source).
- **`Components/` API notes revived**: re-extracted `pub struct/enum/trait/fn` surfaces from `src/` for 872 checked-out components (868 pages updated); pruned **1,248 phantom pages** for components absent from both registry and GitHub; synced 350 stale description lines; index + sidebar now consistent.
- **Navigation completed**: generator now emits "Wiki pages" links from every `Component-*` page to its flat guide and sub-wiki Home (~2,000 pages/wiki); 320+324 rich `Home.md` pages cross-linked; 231 orphaned `Development`/`Architecture`/`CONFIGURATION` sub-pages linked.
- **Phantom/duplicate purge**: 35+29 flat pages for nonexistent components (legacy `oma*` stubs, roadmap pages), 12 bare-name duplicates, 3 phantom component variants — all verified absent from registry AND GitHub before deletion; dead index/category links cleaned.
- **Link integrity**: umbrella now reports **zero dead internal links** outside `docs/imported/` (Components sidebar pruned of 1,248 dead entries, 124 never-created See Also bullets removed, ~30 sub-wiki `/Home`+`../` fixes, repo-file links repointed to GitHub blob URLs, `file://` machine-local links de-linked). Staging: **zero dead internal links** total.
- **Remaining**: ~500 registry descriptions still placeholder-grade but unfixable without inventing metadata (~428 repos don't exist on GitHub; ~136 live repos have stub-only READMEs). `docs/imported/` archive and per-repo `.wiki.git` init remain maintainer-gated.

## Audit snapshot: 2026-12-20 (wiki deep-clean)

Second wiki pass after the morning registry sync — focus on link integrity, navigation, and hidden sections:

- **Generated pages**: 4,328 `Component-*.md` + `Components.md` regenerated from `COMPONENTS.toml`; `--check` clean on both `SigmaOS.wiki` and `sigmaos-wiki-staging`.
- **Generator improvement** (`SigmaOS-meta/scripts/generate_component_wiki.py`): `--write` now prunes orphaned generated pages (marker-guarded so hand-written `Component-*` pages survive); `--check` reports them. Removed the phantom `SigmaOS-probe-delete-me` registry entry and page.
- **Broken links repaired**: ~380 across both wikis — `../SigmaOS-x/README.md` → `/Home`, bare refs → `/Home` or `Component-*` pages, 6,658 root-relative links inside `Components/` fixed to sibling-relative, case-mismatched `Development-Guidelines` normalized, dead see-also bullets removed where no target exists.
- **Case-collisions eliminated**: 11 stub/rich page pairs in the umbrella wiki (kept rich page, repointed links) and `COMPONENTS.md`/`SECURITY.md` collisions in staging (renamed to `Component-Inventory.md`, stub deleted).
- **Hidden sections surfaced**: `Components/` API-notes section (3,331 pages) linked from Home + sidebar with honest stale-count note; staging `handbook/` added to sidebar.
- **Navigation**: `_Sidebar.md` added to both wikis; `Plans-and-Design-Index.md` created indexing 324 previously-unreachable planning/design pages; `Debian-Edition-Parity-Checklist` linked from Home.
- **Sub-wiki interconnect**: ~3,300 thin `SigmaOS-*/Home.md` stubs now link to their `Component-*` registry page (or flat guide when no registry page exists).
- **Known remaining**: `docs/imported/` archive (~11.5k README snapshots, 182 MB) intentionally kept — scope note corrected; per-repo `.wiki.git` push verified impossible without first web-UI wiki edit (clone → "Repository not found"), still maintainer-gated.

## Audit snapshot: 2026-12-21 (installer e2e green; docs sweep)

- **Installer e2e green end-to-end on BOTH firmwares**: `debian-installer-e2e` passed Phase A (unattended d-i install, zero prompts), Phase B (installed-fs verification), and Phase C (installed-system serial boot) on BIOS (run `50845221369`) and UEFI/OVMF (run `51259805934`). The workflow matrixes a `firmwares` JSON input (default `["bios","uefi"]`) — validation dispatch `51264858658` ran both legs green in one run. UEFI path patches the ISO's split GRUB config (`install_start*.cfg` linux lines + `grub.cfg` serial/default/timeout) and reuses Phase-A OVMF_VARS for Phase C. Fix chain: preseed owner fields (#10), grub bootdev cmdline preseed, serial completion signals (#13), `/boot` mount + rootfs detection (#14), grub split-config + timeout fixes.
- **Placeholder descriptions eliminated**: every placeholder variant across `STATUS.md`, `COMPONENT.toml`, `README.md`, `wiki/Home.md`, and `wiki/*_Wiki.md` (~400 repos) replaced with real registry/crate-doc/README-sourced descriptions; honest "(declared scaffold)" fallbacks where no source exists.
- **ISO wiki Debian coverage**: Home/Installation/Package-Management/Updates-and-Rollback/Security all document the trixie edition; parity checklist marks unattended install ✅.

## Audit snapshot: 2026-12-20 (Debian gap-closing)

Progress against `SIGMAOS_DEBIAN_GAP_PLAN.md` (LMDE-style Debian trixie edition):

- **Phase 1**: `trixie` codename pin + `snapshot.debian.org` pin verified; `--validate-only` passes (71 packages); workflow_dispatch reproducibility job added — **VERIFIED byte-identical** SHA-256 `da2239a3…8c1d` across pinned double build (run `51010218156`); fix chain: SDE=HEAD-time pin, squashfs `-mkfs-time`/`-all-time` + `config/rootfs/excludes` for apt pkgcache, gzip `-n`, cpio `-m`+SDE touch+`--reproducible`, exec-bit wrappers.
- **Phase 2**: `SigmaOS-pkgs-deb` reprepro `trixie-sigmaos` tooling complete (publish/keyring/metapackage builders, all tests pass) + new `trixie-sigmaos-security` suite with `--suite`/`SIGMAOS_DEB_SUITE`; lintian CI gate added. Component `.deb`s exist for `sigmaos-changelog`, `sigmaos-doctor`, `sigmaos-welcome`, `sigmaos-live-credentials`; overlay-pipeline test exercises 5 debs end-to-end. **Repo live:** `SigmaOS-pkgs-deb` created; `publish-repo.yml` publishes `trixie-sigmaos` (amd64+arm64: `sigmaos-base`, `sigmaos-desktop-xfce`, `sigmaos-changelog`, `sigmaos-doctor`, `sigmaos-welcome`, `sigmaos-live-credentials`) to GitHub Pages — verified apt-consumable (run `51041204229`). Signed publish pending maintainer GPG key custody (runbook in `SigmaOS-pkgs-deb/wiki/pkgs-deb_Wiki.md`).
- **Phase 3**: d-i preseed path expanded (guided LVM, trixie mirror, xfce-desktop, `sigmaos` user with interactive password — liveuser creds never copied, root locked); `sigmaos-debian-extras.service` installs `sigmaos-base` on first boot when the overlay source exists. Calamares Path A spike still pending.
- **Phase 4**: `trixie-sigmaos-security` origin whitelisted in `unattended-upgrades`; `sigmaos-changelog render-debian` verified `dpkg-parsechangelog`-valid + autopkgtest smoke added; SECURITY.md covers Debian scope/channels.
- **Phase 5/6**: doctor gained Wi-Fi/print-queue/suspend probes; `Debian-Edition-Parity-Checklist.md` + `Coming-From-Debian.md` wiki pages published; `publish-debian-release` CI job signs ISO (GPG via `SIGMAOS_GPG_KEY_FILE`) and publishes rolling `sigmaos-debian-rolling`.
- `make debian-audit`: **170/170 passed**.

## Audit snapshot: 2026-12-19 (wiki + skills sync)

- Registry: **4,327 declarations**, 4,327 unique component names (up from 4,316 on 2026-12-14).
- Central wiki (`SigmaOS.wiki.git`): all 4,327 generated `Component-*.md` pages regenerated from `COMPONENTS.toml` and verified clean by `generate_component_wiki.py --check`; 2,829 pages refreshed, `Components.md` index rebuilt, and the orphaned `SigmaOS-probe-delete-me` page removed (registry entry no longer declared). Same regeneration applied to `sigmaos-wiki-staging`.
- Per-repo agent skills: `.agents/skills/*-maintenance/SKILL.md` coverage is complete across the fleet; ~1,942 files had invalid YAML frontmatter (unquoted `description:` containing `: `) and were repaired fleet-wide — 0 parse failures in the final 1,971-file scan. Ten scaffold-only components that exist solely in the secondary `~/sigmaos` checkout (about, archive, disk, files, image-viewer, media-player, notify, pkg, power, text-editor) received maintenance skills.
- Global skill library (`~/.config/devin/skills/`): 123 entries covering maintenance, development, release, security, and OS-integration concerns; `sigmaos-secrets-audit` added for credential-leak prevention.
- Secrets posture: fleet-wide pattern scan (private keys, cloud tokens, credentialed URLs) across sigmaos-work found only test fixtures and `${GITHUB_TOKEN}` env interpolation — no real leaks; per-repo skills' `security_auth` domain rules extended (debug-off default, scoped DB/cloud credentials, fail-closed credential inputs). `AGENTS.md` skill-pointer coverage is 1,949/1,949.

## Audit snapshot: 2026-12-14 (fleet sync)

`make verify` in the SigmaOS connector (`SigmaOS-meta`) passed: registry audits, `bash -n` lint, and doctor (29 pass / 2 warn / 0 fail; the two warnings are aspirational `SigmaOS-installer`/`SigmaOS-hub` checkouts).

- Registry: **4,316 entries**, 4,316 unique component names, 0 duplicates, 0 invalid entries; all 21 `*-wiki` documentation repos and the GNU coreutils fleet are now declared.
- Local fleet: **1,910 checkouts**, 0 dirty worktrees, 0 missing `origin`, 0 origin/registry mismatches, 0 divergent branches (all unpushed commits pushed; 197 divergent repos reconciled, including 4 unrelated scaffold histories merged with local content winning).
- GitHub: all declared coreutils repos now exist and are pushed (25 created under repository-creation rate limiting); `unregistered_account_repositories` = 0. Only documented placeholder `SigmaOS-udev` remains an empty repo (implementation pending, noted in registry).
- Central wiki (`SigmaOS.wiki.git`): regenerated component index (4,316 pages) and ~10,500 generated component pages synced from `sigmaos-wiki-staging`; hand-written pages preserved.
- SigmaOS-ISO: Debian live-session credentials merged (PR #4); CI gates repaired and merged (PR #5) — shellcheck now scans only shebang scripts, SC2144 glob bugs fixed, `gen-swappable-docs.sh` rewritten in python3, actions SHA-pinned.
- Known maintainer-gated items: per-repo `.wiki.git` materialization requires one web-UI visit per repo; `SigmaOS-kernel` local branch `local/unpublished-kernel-history` (146 commits incl. pledge/unveil + io_uring work) awaits a merge/archive decision; 2,404 registry entries have no local checkout (cloned on demand via `make hub-connect`).

Audit snapshot: **2026-12-10**. This page records measurable repository and registry checks; registry metadata does not prove implementation maturity.

## Connector verification

`make verify` in the SigmaOS connector completed successfully:

- Registry audit: 4,066 entries and 4,066 unique component names; no duplicate declarations.
- Consolidation audit: 13 suites and 150 constituents; no missing registry names, self references, or constituents assigned to multiple suites. Twenty-five constituents have no local checkout.
- Latest local fleet audit: 1,666 Git checkouts, 2,400 declared components without a local checkout, and 460 dirty worktrees. All checked-out remotes matched their registry URLs; all 1,666 checkouts have `COMPONENT.toml` and a workflows directory, and 1,665 have a recognized license file. Dirty worktrees were left untouched.
- Source-document audit of local `origin/main` trees: 1,666 trees were available; 1,664 contain `.md` or `.txt` files, totaling 26,917 files. The connector and SigmaOS-mmdebstrap are clean; the remaining component docs still need their owning Wiki pages verified and migrated before source files can be removed. No mass component deletion was performed.
- Before the latest documentation-policy edits, `make verify` passed 30/30 doctor checks with no warnings or failures; the active installer entry resolved to `SigmaOS-live-installer`.
- Shell syntax checks for the files changed in the documentation-policy update passed. The full `make verify` target was not rerun after that update.
- The connector `main` branch has no tracked `.md`, `.MD`, `.txt`, or `.TXT` files. CI now rejects tracked Markdown and text files on source branches.

Counts are local-workspace results, not a live GitHub account inventory. Dirty-worktree counts can change as component work proceeds.

## Branch and pull-request checks

- Account-wide read-only GraphQL audits completed on 2026-12-10: all 1,828 owner repositories named `SigmaOS` or `SigmaOS-*` have exactly one branch (`main`), use it as the default, and have no open pull requests; no repository detail records were unavailable.
- After the requested feature update, 1,823 of 1,828 repositories have Wikis enabled. Five archived repositories are read-only and stayed disabled: `SigmaOS-pantheon`, `SigmaOS-parted`, `SigmaOS-plymouth-themes`, `SigmaOS-telemetry`, and `SigmaOS-zeromq`. A scoped remote check found no Wiki `main` branch for `SigmaOS-kernel`, `SigmaOS-filesystem`, `SigmaOS-security`, or `SigmaOS-ISO`.
- The SigmaOS connector is on `main`; its doctor check confirms the expected branch.
- `SigmaOS-kernel` was checked against GitHub on 2026-12-10: only `main` exists and there are no open pull requests.
- The central SigmaOS Wiki branches were audited by ancestry. `master` descended from `main` by 89 commits; all wiki pages were fast-forwarded into `main`, which is now the sole intended branch.

The audit covers owner repositories with these names, and reports branches beyond its 100-branch per-repository page limit for review. It does not inspect forks or organizations where the owner is not the authenticated account.

## Security work recorded

- `SigmaOS-kernel` pledge activation now uses an atomic one-time transition. Unveil policy rejects non-canonical absolute paths and invalid permission sets, while nested path rules use the most-specific match.
- Thirteen standalone pledge/unveil tests passed. The full `cargo test --offline --lib` run did not complete on the available host during compilation; this page does not claim a full kernel test pass.
- GitHub reports `hasWikiEnabled=true` for `SigmaOS-kernel`, but its `.wiki.git` remote returns “Repository not found”; an initialization push was rejected. Its corrected Home page remains staged in the wiki-staging repository until GitHub materializes that Wiki.

## Registry and documentation policy

- `COMPONENTS.toml` is the connector's declaration source. The generated `Components.md` index and `Component-*.md` pages mirror that registry.
- Current registry membership does not prove that a component repository exists on GitHub, has a local checkout, builds, or is production-ready.
- Component implementation and release evidence belongs in each component repository's manifest, CI, and release history.
- Use the connector's read-only audits to refresh this snapshot after fleet changes.
