# SigmaOS Fleet Status

Audit snapshot: **2026-12-10**. This page records measurable repository and registry checks; registry metadata does not prove implementation maturity.

## Connector verification

`make verify` in the SigmaOS connector completed successfully:

- Registry audit: 4,066 entries and 4,066 unique component names; no duplicate declarations.
- Consolidation audit: 13 suites and 150 constituents; no missing registry names, self references, or constituents assigned to multiple suites. Twenty-five constituents have no local checkout.
- Local fleet audit: 1,666 Git checkouts, 2,400 declared components without a local checkout, and 77 dirty worktrees at audit time. All checked-out remotes matched their registry URLs.
- Connector doctor: 30 checks passed, with no warnings or failures. The active installer entry resolves to `SigmaOS-live-installer`.
- All tracked connector shell scripts passed `bash -n`.

Counts are local-workspace results, not a live GitHub account inventory. Dirty-worktree counts can change as component work proceeds.

## Branch and pull-request checks

- The SigmaOS connector is on `main`; its doctor check confirms the expected branch.
- `SigmaOS-kernel` was checked against GitHub on 2026-12-10: only `main` exists and there are no open pull requests.
- The central SigmaOS Wiki branches were audited by ancestry. `master` descended from `main` by 89 commits; the content was fast-forwarded to `main`, and the redundant `master` ref is being removed.

This is not an account-wide branch audit. Verify an individual component's GitHub branches and pull requests before making component-specific claims.

## Security work recorded

- `SigmaOS-kernel` pledge activation now uses an atomic one-time transition. Unveil policy rejects non-canonical absolute paths and invalid permission sets, while nested path rules use the most-specific match.
- Thirteen standalone pledge/unveil tests passed. The full `cargo test --offline --lib` run did not complete on the available host during compilation; this page does not claim a full kernel test pass.
- The kernel's GitHub Wiki has not been initialized. Its component-specific status remains staged in the wiki-staging repository until that wiki is created.

## Registry and documentation policy

- `COMPONENTS.toml` is the connector's declaration source. The generated `Components.md` index and `Component-*.md` pages mirror that registry.
- Current registry membership does not prove that a component repository exists on GitHub, has a local checkout, builds, or is production-ready.
- Component implementation and release evidence belongs in each component repository's manifest, CI, and release history.
- Use the connector's read-only audits to refresh this snapshot after fleet changes.
