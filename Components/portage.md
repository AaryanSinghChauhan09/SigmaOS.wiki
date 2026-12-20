# SigmaOS-portage

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Portage package-db model — /var/db/pkg, .ebuild atoms, emerge sets

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-portage

## API surface

- struct `PackageId`
- fn `parse()`
- fn `pv()`
- fn `full()`
- fn `split_category()`
- struct `Atom`
- fn `parse_atom()`
- fn `dep_alternatives()`
- struct `InstalledPkg`
- fn `load_db()`
- fn `keyword_ok()`
- fn `satisfies()`
- fn `find_backend()`
- fn `run_backend()`
