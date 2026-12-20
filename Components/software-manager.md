# SigmaOS-software-manager

**Engine:** `software_manager`  
**Category:** Package Management  
**Language:** shell

GUI/CLI software store (search, install, remove)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-software-manager

## API surface

- enum `InstallStatus`
- enum `SoftwareSource`
- struct `SoftwarePackage`
- struct `SigmaSoftwareManager`
- fn `new()`
- fn `add_package()`
- fn `get_packages()`
- fn `get_package()`
- fn `get_package_mut()`
- fn `install_package()`
- fn `remove_package()`
- fn `update_package()`
- fn `get_installed_packages()`
- fn `search_packages()`
- enum `RegistryError`
- struct `Registry`
- fn `register()`
- fn `get()`
- fn `remove()`
- fn `len()`
- fn `is_empty()`
- fn `entries()`
- fn `save_to()`
- fn `load_from()`
- struct `Component`
- fn `name()`
