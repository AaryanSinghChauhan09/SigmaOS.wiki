# SigmaOS-rdbms-postgresql

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS PostgreSQL RDBMS component - Rust implementation with AAA tests

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-postgresql

## API surface

- struct `Component`
- enum `ComponentStatus`
- enum `ComponentError`
- struct `ComponentRegistry`
- fn `new()`
- fn `register()`
- fn `get()`
- fn `activate()`
- fn `list()`
- fn `detected_binary()`
- fn `detected_pkgconfig()`
- fn `detected_desktop()`
- fn `detect_version()`
- fn `status_report()`
