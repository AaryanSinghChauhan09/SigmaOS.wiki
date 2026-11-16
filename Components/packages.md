# SigmaOS-packages

**Engine:** `pkg_core`  
**Category:** Package Management  
**Language:** rust

Validated package catalog, deterministic dependency planning, and installed-package metadata inventory; does not install packages or verify artifact bytes

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-packages

## API surface

- struct `PackageMeta`
- struct `PackageCatalogEntry`
- struct `PackageCatalog`
- struct `PackageManager`
- enum `PackageError`
- fn `add()`
- fn `get()`
- fn `install()`
- fn `is_installed()`
- fn `list_installed()`
- fn `new()`
- fn `record_installed()`
- fn `remove_record()`
- fn `resolve_dependency_order()`
- fn `validate()`
