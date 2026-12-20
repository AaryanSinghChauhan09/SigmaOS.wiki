# SigmaOS-pacman-contrib

**Engine:** `package_tools`  
**Category:** Package Management  
**Language:** c

Pacman contrib tools with ALPM version checks, cache pruning, and SHA-256 PKGBUILD checksums (upstream: archlinux/pacman-contrib)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib

## API surface

- fn `vercmp()`
- struct `PendingUpdate`
- fn `check_updates()`
- fn `render_updates()`
- enum `ContribError`
- struct `PackageEntry`
- fn `parse_syncdb_desc()`
- fn `parse_pkginfo()`
- struct `RepoDb`
- fn `add()`
- fn `get()`
- fn `names()`
- fn `load_db_dir()`
- fn `load_localdb()`
- enum `Severity`
- struct `Finding`
- struct `PkgMeta`
- struct `PkgFile`
- fn `new()`
- fn `dir()`
- fn `symlink()`
- fn `check_package()`
- fn `summarize()`
- enum `PacSuffix`
- fn `suffix()`
- struct `PacFile`
- fn `classify()`
- fn `find_pac_files()`
- enum `DiffOp`
- fn `diff_lines()`
- enum `MergeAction`
- fn `merge_action()`
- struct `PacSummary`
- struct `Mirror`
- fn `parse_mirrorlist()`
- struct `RankedMirror`
- fn `rank()`
- fn `render_ranked()`
- fn `probe()`
- fn `rank_by_probing()`
