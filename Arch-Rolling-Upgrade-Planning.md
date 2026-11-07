# Arch Inspired Rolling Upgrade Planning

`sigpkg::rolling_release::RollingReleaseManager` now checks installed package
versions against an explicitly supplied sync database snapshot. It no longer
returns a fabricated `sigma-core` update when no repository data is present.

## Upgrade flow

1. The repository layer calls `replace_sync_database` with one complete
   snapshot of package names and available versions.
2. `check_updates` reports only installed packages whose snapshot version is
   newer, ordered with the manager's critical package heuristic first.
3. `apply_updates` builds that complete plan and checks every installed
   version still matches before changing any in-memory package version.
   A stale plan returns an error without applying part of the plan.
4. Each successful update is recorded in history for rollback support.

Arch recommends a full system upgrade after refreshing repository databases
because partial upgrades can leave dependent packages incompatible. SigmaOS's
current manager models a consistent snapshot and preflight, while its caller
still needs to provide a complete repository view.

## Scope

This manager is an update planning model. It does not download package files,
resolve dependency constraints, verify signatures, or install files on disk.
The repository service and package transaction layer must perform those steps
before treating a plan as a system upgrade.

## Arch Linux references

- [ArchWiki: System maintenance](https://wiki.archlinux.org/title/System_maintenance)
  explains why partial upgrades are unsupported and recommends full upgrades.
- [pacman(8)](https://man.archlinux.org/man/pacman.8.en) documents `--sysupgrade`
  as upgrading installed packages when newer repository versions are available.
