# SigmaOS-aur-helper

**Engine:** `aur_client`  
**Category:** Package Management  
**Language:** rust

AUR helper for Arch Linux package management with yay/parcli equivalent functionality

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aur-helper

## API surface

- fn `run()`
- fn `aur_git_base()`
- struct `PackageManager`
- fn `new()`
- fn `clone_package()`
- fn `build_package()`
- fn `install_package()`
- fn `remove_package()`
- fn `foreign_packages()`
- fn `installed_version()`
- fn `is_installed()`
- fn `vercmp()`
- fn `rpc_url()`
- struct `AurPackage`
- struct `AurClient`
- fn `with_url()`
- fn `search()`
- fn `info()`
- fn `multiinfo()`
