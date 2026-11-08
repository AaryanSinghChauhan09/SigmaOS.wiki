# Branch and pull request hygiene

Run `python3 scripts/audit_github_branches.py` from the SigmaOS umbrella
checkout to inventory branch and open-PR state across all owner repositories
named `SigmaOS` or `SigmaOS-*`. The audit is read-only; it does not fetch
checkouts or modify branches.

## GitHub inventory — 2026-11-08

- 1,081 SigmaOS repositories were audited.
- 1,076 have exactly one branch, named `main`, and no open pull requests.
- Five are empty repositories with no default branch or branches:
  `SigmaOS-bsd-dragonfly`, `SigmaOS-emacs-3d-operations-theme-directory`,
  `SigmaOS-GTK-`, `SigmaOS-probe-delete-me`, and `SigmaOS-sigma-system`.
- No open pull requests were returned for the owner’s repositories.

Empty repositories were left intact. Before deleting any non-main branch in a
future audit, compare its commit with `main`, confirm it has no open PR, and
preserve any release or support branch with a distinct purpose.
