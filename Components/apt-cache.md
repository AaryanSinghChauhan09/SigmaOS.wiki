# SigmaOS-apt-cache

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

apt-cache package index: PackageRecord store with search/show queries. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-cache

## API surface

- enum `ListsError`
- fn `index_files()`
- fn `decompress()`
- fn `parse_packages()`
- fn `load_dir()`
- enum `CacheError`
- struct `PackageRecord`
- fn `new()`
- struct `PackageCache`
- fn `load()`
- fn `search()`
- fn `show()`
- fn `records()`
- fn `len()`
- fn `is_empty()`
- fn `depends_names()`
- fn `rdepends()`
- fn `dep_closure()`
- struct `DepClause`
- enum `VersionRel`
- fn `parse_dep_clauses()`
- fn `parse_dep_names()`
- fn `debian_version_cmp()`
