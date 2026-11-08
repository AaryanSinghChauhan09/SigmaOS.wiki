# Consolidation registry audit

`CONSOLIDATION.toml` is a target plan for cohesive suites. It is not evidence
that every listed repository has already been migrated. Run
`python3 scripts/audit_consolidation.py` to compare it with `COMPONENTS.toml`
and local checkouts before merging or archiving repositories.

## Audit — 2026-11-08

- 13 suites and 13 registered canonical repositories.
- 166 distinct constituent names are listed.
- 100 constituent names are not in `COMPONENTS.toml` and need reconciliation.
- 79 of those names match existing owner repositories; 21 are absent from the
  owner account.
- 8 of the listed constituent names have no local checkout.
- No canonical component is listed as its own constituent, and no constituent
  is assigned to multiple suites.

The audit keeps planned aliases visible without silently treating them as
published, active repositories. Reconcile each missing name against repository
ownership and code before moving implementation or closing a repository.

The GitHub-aware audit is read-only and can be run with
`python3 scripts/audit_consolidation.py --github`. It compares names from the
consolidation plan with repositories visible to the authenticated GitHub
account; a matching repository name does not establish that its code has been
consolidated or that it should be archived.

The canonical creative suite is
[`SigmaOS-craft-core`](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-core),
which owns the shared project manifest, asset metadata, and format-plugin
contract.
