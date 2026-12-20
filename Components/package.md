# SigmaOS-package

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** unknown

Package component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-package

## API surface

- enum `PkgbuildError`
- struct `Pkgbuild`
- fn `new()`
- fn `name()`
- fn `pkgver()`
- fn `pkgrel()`
- fn `arch()`
- fn `depends()`
- fn `makedepends()`
- fn `source()`
- fn `env()`
- fn `validate()`
- fn `render()`
- fn `deps()`
- fn `build_deps()`
- fn `sources()`
- fn `arches()`
- fn `parse()`
- struct `Component`
- struct `PacmanPackage`
- fn `add_dependency()`
- fn `add_opt_dependency()`
- fn `add_conflict()`
- fn `add_file()`
- struct `PacmanDatabase`
- fn `add_package()`
- fn `add_local_package()`
- fn `add_sync_database()`
- fn `get_package()`
- fn `get_local_package()`
- fn `search_packages()`
- fn `get_dependencies()`
- fn `is_installed()`
- fn `list_packages()`
- fn `list_installed_packages()`
- fn `get_package_size()`
- fn `get_installed_size()`
- struct `PacmanPackageManager`
- fn `install()`
- fn `remove()`
