# SigmaOS-bin

**Engine:** `system_core`  
**Category:** System Services  
**Language:** rust

This package contains Rust command-line entry points for SigmaOS and package-management experiments. The source tree defines binaries in src/bin/, including sigmaos, sigpkg, and sigma_pkg, and exposes a SystemBinaries library module.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bin

## API surface

- struct `Tool`
- struct `Component`
- enum `ToolError`
- fn `name()`
- fn `new()`
- fn `run()`
