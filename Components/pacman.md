# SigmaOS-pacman

**Engine:** `pkg_manager`  
**Category:** Package Management  
**Language:** shell

Pacman compatible package tooling with makepkg source checksums and Arch PKGBUILD name/version/release validation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman

## API surface

- struct `AurHelper`
- struct `AurPackage`
- struct `CacheEntry`
- struct `PackageCache`
- struct `PacmanConfig`
- struct `PackageDatabase`
- struct `DependencyResolver`
- struct `PackageGroup`
- struct `Hook`
- struct `InstallTransaction`
- struct `PackageInstaller`
- struct `Package`
- struct `PackageScripts`
- struct `Pacman`
- struct `PackageUpdate`
- struct `FileEntry`
- struct `PacmanPackage`
- struct `PacmanDatabase`
- struct `PacmanPackageManager`
- struct `Repository`
- enum `ComponentError`
- enum `InstallStep`
- enum `TransactionStatus`
- enum `Operation`
- fn `add()`
- fn `add_conflict()`
- fn `add_dependency()`
- fn `add_file()`
- fn `add_group()`
- fn `add_hook()`
- fn `add_local_package()`
- fn `add_mirror()`
- fn `add_operation()`
- fn `add_opt_dependency()`
- fn `add_package()`
- fn `add_repo()`
- fn `add_step()`
- fn `add_sync_database()`
- fn `build_package()`
- fn `check_conflicts()`
- fn `check_file_conflicts()`
- fn `check_files()`
- fn `cleanup_expired()`
- fn `clear_mirrors()`
- fn `conflicts()`
- fn `create_transaction()`
- fn `dependencies()`
- fn `duration()`
- fn `execute()`
