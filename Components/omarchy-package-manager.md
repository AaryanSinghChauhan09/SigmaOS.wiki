# SigmaOS-omarchy-package-manager

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** `rust`

Package Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-package-manager

## API surface

- struct `Version`
- struct `Package`
- struct `Installed`
- struct `Repo`
- struct `FakeBackend`
- struct `TxEntry`
- struct `OmarchyPackageManager`
- enum `InstallReason`
- enum `PmError`
- enum `TxOp`
- trait `PkgBackend`
- fn `parse()`
- fn `to_string()`
- fn `new()`
- fn `add_repo()`
- fn `remove_repo()`
- fn `set_repo_enabled()`
- fn `repos()`
- fn `candidate()`
- fn `search()`
- fn `upgrades()`
- fn `orphans()`
- fn `resolve_deps()`
- fn `plan_install()`
- fn `install()`
- fn `remove()`
- fn `upgrade()`
- fn `plan_upgrade()`
- fn `installed_list()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
