# SigmaOS-state

**Engine:** `meta_concept`  
**Category:** Documentation  
**Language:** rust

SigmaOS state component (Arch Linux inspired) (upstream: archlinux/state)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-state

## API surface

- enum `StateError`
- struct `PkgbuildInfo`
- fn `full_version()`
- fn `parse_pkgbuild()`
- struct `RepoArch`
- fn `parse()`
- fn `dir_name()`
- struct `PackageEntry`
- fn `has_pkgbuild()`
- struct `StateIndex`
- fn `get()`
- fn `in_repo()`
- fn `len()`
- fn `is_empty()`
- fn `scan_state()`
