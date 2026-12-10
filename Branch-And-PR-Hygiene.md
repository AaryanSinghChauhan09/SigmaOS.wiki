# Branch and pull request hygiene

Run `python3 scripts/audit_github_branches.py` from the SigmaOS umbrella
checkout to inventory branch and open-PR state across all owner repositories
named `SigmaOS` or `SigmaOS-*`. The audit is read-only; it does not fetch
checkouts or modify branches.

## GitHub inventory — 2026-12-10

- 1,821 SigmaOS repositories were audited.
- All 1,821 have exactly one branch, named `main`, use it as the default, and have no open pull requests.
- No branches were deleted; the audit found no extra branches to review.

The audit covers owner repositories named `SigmaOS` or `SigmaOS-*`; it does not
include forks or repositories under other owners. Branch listings are capped at
100 per repository, with truncation reported for manual review. Before deleting
any branch in a future audit, compare its commit with `main`, check open PRs,
and preserve release or support branches with a distinct purpose.
