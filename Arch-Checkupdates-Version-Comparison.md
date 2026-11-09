# Arch Inspired checkupdates Version Comparison

SigmaOS's `sigpkg::pacman_contrib::CheckUpdatesEngine` previously treated any
different version string as an available update. That could label downgrades
as updates and misorder numeric versions such as `1.10` and `1.9`.

## Current behavior

- Uses a version comparator that understands numeric epochs, alphanumeric
  package-version segments, and package releases when both sides specify one.
- Compares numeric segments by value, ignoring leading zeroes; numeric
  segments sort after alphabetic segments.
- Emits a pending update only when the sync version compares newer than the
  installed version. Equal versions and downgrades are omitted.
- Returns `None` from the public comparator for malformed epoch or release
  forms; the update scan does not turn those values into upgrades.

This implements the common ALPM version cases needed by `checkupdates`. It is
a SigmaOS Rust implementation, not a call into libalpm, so unusual delimiter
and encoding edge cases should be checked against `vercmp` before claiming
complete compatibility.

## Arch Linux references

- [vercmp(8)](https://man.archlinux.org/man/core/pacman/vercmp.8.en) documents
  the Arch version comparison command, including epochs and optional pkgrel.
- [alpm-pkgver(7)](https://man.archlinux.org/man/alpm-pkgver.7.en) describes
  numeric and alphabetic version segments and their ordering.
