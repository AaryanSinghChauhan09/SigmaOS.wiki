# Repository Consolidation

SigmaOS maintains **one repository per component**. Auto-generated variant
repos (suffix duplicates like `-tool`, `-3d-`, `-kernel`, versioned copies
like `neovim-0.5`…`neovim-0.10`) are consolidated into their canonical repo.

## Policy

- Canonical repo = shortest/base name (e.g. `SigmaOS-neovim`)
- Variants are **archived** on GitHub (reversible via unarchive), never deleted
- Variants are excluded from the push pipeline (`push_list.txt`)
- The full mapping lives in `SigmaOS/consolidation-map.yaml`

## Local deduplication

Byte-level `diff -r` across all 65 mapped pairs: only `SigmaOS-iso` and
`SigmaOS-gtk` were truly identical to their canonicals — those local dirs
were removed. The other 63 pairs have real content differences and are kept.

GitHub-side deletion of archived variants is pending the `delete_repo
token scope` (`gh auth refresh -h github.com -s delete_repo`).

## Archived so far

`appimage-tools`, `arch-3d-kernel`, `arch-tools`, `backup-tool`,
`bluetooth-tool`, `notification-center-plugin` → their canonical repos.

Semantic components that merely share a suffix (e.g. `arch-kernel`,
`packages-tools`, `file-manager`) are **not** consolidated — suffix alone
doesn't imply duplication.

## Case variants

GitHub repo names are case-insensitive, so `SigmaOS-GTK`/`SigmaOS-gtk`,
`SigmaOS-ISO`/`SigmaOS-iso`, `SigmaOS-NVIDIA`/`SigmaOS-nvidia`, etc. resolve
to a single remote. Canonical casing is recorded in `consolidation-map.yaml`
v2; non-canonical local dirs are excluded from the push pipeline.

## Content-identity note

~2,500 repos share an identical normalized `lib.rs` template hash — these are
distinct components (kdevelop, sddm, cpufreq…) that are stubs awaiting real
implementations, **not** duplicates. Consolidation keys on name variants and
semantic similarity, not boilerplate equality.
