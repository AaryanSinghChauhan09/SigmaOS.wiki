# SigmaOS Fleet Status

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
