# SigmaOS-mint

**Engine:** `Rust`  
**Category:** Distribution  
**Language:** 

Linux Mint update-manager model — apt sources, upgrade candidates, actions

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
