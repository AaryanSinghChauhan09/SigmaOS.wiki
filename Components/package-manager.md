# SigmaOS-package-manager

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** unknown

package manager component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-package-manager

## API surface

- enum `PackageFormat`
- enum `PackageState`
- struct `Package`
- fn `new()`
- fn `set_state()`
- fn `set_size()`
- fn `is_installed()`
- fn `has_update()`
- struct `Repository`
- fn `enable()`
- fn `disable()`
- fn `is_enabled()`
- struct `SigmaPackageManager`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_package()`
- fn `remove_package()`
- fn `get_package()`
- fn `list_packages()`
- fn `list_packages_by_format()`
- fn `list_installed_packages()`
- fn `list_updatable_packages()`
- fn `install_package()`
- fn `remove_installed_package()`
- fn `update_package()`
- fn `add_repository()`
- fn `remove_repository()`
- fn `get_repository()`
- fn `list_repositories()`
- fn `list_enabled_repositories()`
- fn `search_packages()`
- fn `package_count()`
- fn `repository_count()`
- fn `init_sigmapackagemanager()`
- fn `get_sigmapackagemanager()`
- enum `ComponentError`
- enum `PackageManagerError`
- struct `TransactionHistory`
- fn `push()`
