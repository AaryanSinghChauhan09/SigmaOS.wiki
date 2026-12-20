# SigmaOS-portage

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Gentoo Portage package management compatibility layer with ebuild support, USE flags, and source-based compilation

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
