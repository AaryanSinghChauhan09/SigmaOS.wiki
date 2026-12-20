# SigmaOS-packages-kit

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** shell

apt/dpkg transaction kit (aptkit-style)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-packages-kit

## API surface

- enum `Architecture`
- fn `parse()`
- fn `is_arch_all()`
- enum `Section`
- struct `Version`
- fn `new()`
- enum `PkgError`
- struct `Package`
- fn `validate_name()`
- fn `id()`
- struct `PackageBuilder`
- fn `name()`
- fn `version()`
- fn `arch()`
- fn `section()`
- fn `description()`
- fn `installed_size_kb()`
- fn `maintainer()`
- fn `depends()`
- fn `conflicts()`
- fn `build()`
- enum `TransactionState`
- struct `Transaction`
- fn `advance()`
- fn `is_terminal()`
- struct `DepGraph`
- fn `add_deps()`
- fn `deps_of()`
- fn `packages()`
- fn `install_order()`
- fn `transitive_deps()`
- enum `CacheState`
- struct `PackageCache`
- fn `insert()`
- fn `get()`
- fn `remove()`
- fn `commit()`
- fn `state()`
- fn `generation()`
- fn `len()`
