# SigmaOS-mint

**Engine:** `Rust`  
**Category:** Distribution  
**Language:** 

Mint distribution compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mint

## API surface

- enum `PkgState`
- struct `PkgEntry`
- struct `SourceLine`
- fn `parse_source_line()`
- fn `parse_sources()`
- fn `parse_upgradable()`
- enum `UpdateAction`
- fn `apt_argv()`
- fn `select_upgradable()`
- fn `summarize()`
- fn `find_backend()`
- fn `run_backend()`
