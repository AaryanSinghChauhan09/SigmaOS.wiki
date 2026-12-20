# SigmaOS-rdbms-apache

**Engine:** `component`  
**Category:** Components  
**Language:** rust

Apache ecosystem RDBMS connectors & analytics bridges for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rdbms-apache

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
