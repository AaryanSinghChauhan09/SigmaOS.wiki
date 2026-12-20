# SigmaOS-kbuild

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kbuild Makefile parser — obj-y/m fragments, subdir traversal, flags

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kbuild

## API surface

- fn `find_backend()`
- fn `run_backend()`
- struct `KbuildFile`
- fn `parse()`
- enum `BuildKind`
- struct `DirPlan`
- fn `resolve()`
- fn `link_order()`
