# Arch Inspired Configuration Update Maintenance

SigmaOS's rolling release module now includes a filesystem backed `.pacnew`
handler. Arch's package manager keeps a user's modified configuration intact
and writes a `.pacnew` when it cannot safely reconcile a package's new default.
Those files need review; they should not be overwritten blindly.

## Current implementation

`sigpkg::rolling_release::PacnewHandler` provides:

- Recursive discovery under an explicitly supplied directory. The scanner
  skips symlinks, sorts results, and only replaces its previous snapshot after
  a complete scan succeeds.
- A full-file diff preview read from the current file and its `.pacnew` sibling.
- An explicit merge API that accepts caller reviewed content, preserves an
  existing configuration as `<path>.sigmaos-before-pacnew`, writes through a
  temporary file, then removes the candidate after replacement.
- Explicit discard of a regular `.pacnew` file. I/O failures are returned to
  the caller; successful no-op results are not fabricated.

The handler only scans when `scan_directory` is called and has no implicit
`/etc` target. The caller chooses the scan root and performs any privilege
checks. The merge operation requires already reviewed merged content; the
module does not decide how configuration keys should be combined.

## Arch Linux references

- [ArchWiki: Pacnew and Pacsave](https://wiki.archlinux.org/title/pacman/Pacnew_and_Pacsave)
  explains why package upgrades leave `.pacnew` files for user review and
  recommends comparing before merging.
- [ArchWiki: System maintenance](https://wiki.archlinux.org/title/System_maintenance)
  recommends handling these files promptly after upgrades.

## Follow up

The current scanner covers `.pacnew` files. A later extension can add
`.pacsave` and `.pacorig` discovery and expose per-file status through the
package update report. Directory ownership, authorization, and conflict-aware
three-way merging remain responsibilities of higher-level services.
