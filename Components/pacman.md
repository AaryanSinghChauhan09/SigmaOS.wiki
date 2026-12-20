# SigmaOS-pacman

**Engine:** `pkg_manager`  
**Category:** Package Management  
**Language:** shell

Pacman compatible package tooling with makepkg source checksums and Arch PKGBUILD name/version/release validation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman

## API surface

- struct `PackageDatabase`
- fn `default_path()`
- fn `new()`
- fn `with_path()`
- fn `init()`
- fn `save()`
- fn `add()`
- fn `remove()`
- fn `get()`
- fn `get_installed()`
- fn `is_installed()`
- fn `list()`
- fn `list_installed()`
- fn `search()`
- fn `get_packages_by_file()`
- fn `add_group()`
- fn `get_group()`
- fn `remove_group()`
- fn `list_groups()`
- fn `format_package()`
- struct `Hook`
- fn `execute()`
- fn `matches()`
- fn `parse_hook_file()`
- fn `load_hook_dir()`
- struct `DependencyResolver`
- fn `resolve()`
- fn `check_conflicts()`
- fn `provides()`
- enum `TransactionStatus`
- enum `Operation`
- struct `Transaction`
- fn `new_install()`
- fn `new_remove()`
- fn `add_operation()`
- fn `set_status()`
- fn `set_error()`
- fn `is_pending()`
- fn `is_completed()`
- fn `is_failed()`
