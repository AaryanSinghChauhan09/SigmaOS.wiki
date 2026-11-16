# SigmaOS-packages-tools

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** shell

Package install/remove CLI (captain/gdebi-style)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-packages-tools

## API surface

- struct `CacheEntry`
- struct `PackageCache`
- struct `Config`
- struct `InstallTransaction`
- struct `PackageInstaller`
- struct `Version`
- struct `Package`
- struct `PackageRepository`
- struct `DependencyResolver`
- struct `Service`
- enum `ComponentError`
- fn `add()`
- fn `add_dependency()`
- fn `add_package()`
- fn `add_step()`
- fn `cleanup_expired()`
- fn `create_transaction()`
- fn `execute()`
- fn `from_file()`
- fn `get()`
- fn `get_package()`
- fn `install()`
- fn `is_complete()`
- fn `is_expired()`
- fn `is_running()`
- fn `list_packages()`
- fn `new()`
- fn `parse()`
- fn `process()`
- fn `remove()`
- fn `resolve_dependencies()`
- fn `rollback()`
- fn `search()`
- fn `start()`
- fn `stop()`
- fn `to_file()`
