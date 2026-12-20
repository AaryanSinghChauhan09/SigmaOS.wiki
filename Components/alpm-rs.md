# SigmaOS-alpm-rs

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

SigmaOS alpm-rs component (Arch Linux inspired) (upstream: archlinux/alpm.rs)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alpm-rs

## API surface

- enum `AlpmError`
- struct `Version`
- fn `parse()`
- fn `to_string_full()`
- fn `vercmp()`
- fn `compare_versions()`
- struct `Dep`
- fn `parse_dep()`
- struct `Package`
- fn `parsed_version()`
- fn `satisfies()`
