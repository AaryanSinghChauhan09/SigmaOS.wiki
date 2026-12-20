# SigmaOS-pyalpm

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

ALPM package management interface with database sync, install, remove, and query

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pyalpm

## API surface

- enum `AlpmError`
- struct `Package`
- fn `new()`
- fn `with_description()`
- fn `with_dependencies()`
- enum `TransactionType`
- struct `AlpmDatabase`
- fn `sync()`
- fn `is_synced()`
- fn `add_package()`
- fn `get_package()`
- fn `install()`
- fn `remove()`
- fn `list_installed()`
- fn `list_available()`
- fn `packages()`
- fn `len()`
- fn `is_empty()`
- fn `parse_desc()`
- fn `load_sync_dir()`
- fn `install_with_deps()`
- fn `save_to()`
- fn `load_from()`
