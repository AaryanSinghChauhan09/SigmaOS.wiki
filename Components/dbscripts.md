# SigmaOS-dbscripts

**Engine:** `database_tool`  
**Category:** Databases  
**Language:** rust

SigmaOS dbscripts component (Arch Linux inspired) (upstream: archlinux/dbscripts)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-dbscripts

## API surface

- enum `DbError`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `DbConfig`
- struct `ValidationReport`
- fn `scan_pkgfiles()`
- fn `check_pkgfile()`
- fn `is_debug_package()`
- fn `check_license()`
- fn `check_not_in_repo()`
- fn `check_splitpkgs()`
- fn `check_not_vcs_in_official()`
- fn `validate_staging()`
- struct `RepoDb`
- fn `new()`
- fn `add()`
- fn `remove()`
- fn `load()`
- fn `write_repo_db()`
- fn `repo_add()`
- fn `repo_remove()`
- struct `PkgInfo`
- fn `full_version()`
- fn `file_stem()`
- struct `BuildInfo`
- fn `get()`
- fn `extract_pkginfo()`
- fn `extract_buildinfo()`
- fn `parse_pkginfo()`
- fn `parse_buildinfo()`
