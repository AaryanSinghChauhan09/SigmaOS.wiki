# SigmaOS-apt-file

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Debian Contents-index parser + file-to-package search (apt-file-inspired): owners(), search(), files_of(). + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-file

## API surface

- enum `ComponentError`
- struct `PackageFiles`
- struct `ContentsIndex`
- fn `new()`
- fn `parse()`
- fn `packages()`
- fn `owners()`
- fn `files_of()`
- fn `resolve_package()`
- fn `search()`
- fn `search_glob()`
- fn `merge()`
- fn `load_dir()`
- fn `len()`
- fn `is_empty()`
