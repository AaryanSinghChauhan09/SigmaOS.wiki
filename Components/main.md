# SigmaOS-main

**Engine:** `os_root`  
**Category:** System Services  
**Language:** rust

Top-level Rust workspace for SigmaOS runtime crates, boot, drivers, display, and feature-status tracking

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-main

## API surface

- struct `ConfigSchema`
- struct `SystemAdjuster`
- enum `GovernorMode`
- fn `add_optional_field()`
- fn `add_required_field()`
- fn `as_str()`
- fn `generate_sysctl_conf()`
- fn `governor()`
- fn `migrate_config()`
- fn `new()`
- fn `set_governor()`
- fn `set_swappiness()`
- fn `set_vfs_cache_pressure()`
- fn `swappiness()`
- fn `validate()`
- fn `validate_config()`
- fn `vfs_cache_pressure()`
