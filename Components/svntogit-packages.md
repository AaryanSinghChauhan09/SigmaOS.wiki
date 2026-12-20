# SigmaOS-svntogit-packages

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

SigmaOS svntogit-packages component (Arch Linux inspired) (upstream: archlinux/svntogit-packages)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-svntogit-packages

## API surface

- enum `SvnGitError`
- struct `PkgbuildInfo`
- fn `full_version()`
- fn `parse_pkgbuild()`
- fn `parse_pkgbuild_file()`
- enum `FileChange`
- struct `SyncPlan`
- fn `is_clean()`
- fn `count()`
- fn `plan_sync()`
- fn `plan_package_sync()`
- fn `all_changes()`
- struct `RepoVariant`
- fn `dir_name()`
- struct `PackageEntry`
- fn `file_roots()`
- fn `scan_packages()`
- fn `scan_tree()`
