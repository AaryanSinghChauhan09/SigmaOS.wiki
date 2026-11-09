# Arch Inspired Package Cache Pruning

SigmaOS's `sigpkg::pacman_contrib::PacCacheTrimmer` now uses package version
ordering when planning cache cleanup. It no longer assumes cache entries were
provided oldest first.

## Current behavior

- Groups cache entries by package name and ranks parseable versions using the
  ALPM-aware comparator used by `CheckUpdatesEngine`.
- Retains the newest requested number of versions and reports the older files
  as removal candidates.
- When `remove_uninstalled` is enabled, only package groups with no installed
  entry are pruned; the keep count still applies to those groups.
- Retains entries with malformed versions because their order cannot be
  established safely.
- Returns candidate file names, bytes to free, and the remaining file count.
  It plans pruning and does not itself delete files.

## Arch Linux references

- [paccache(8)](https://man.archlinux.org/man/paccache.8) documents the default
  of keeping three versions and the `--uninstalled` selection option.
- [Arch's paccache implementation](https://github.com/archlinux/pacman-contrib/blob/master/src/paccache.sh.in)
  sorts package archives with `pacsort` before selecting cleanup candidates.

## Follow up

Filesystem discovery and deletion remain the responsibility of a caller that
can apply path validation, permissions, and a dry-run or review step before
removing the returned candidates.
