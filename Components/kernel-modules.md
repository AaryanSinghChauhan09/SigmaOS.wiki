# SigmaOS-kernel-modules

**Engine:** `common_lib`  
**Category:** Kernel  
**Language:** rust

Kernel module registry: deps, topo load order, refcounted unload for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-modules

## API surface

- struct `Kernel`
- struct `Event`
- struct `KernelModules`
- enum `KernelModulesError`
- fn `add_event()`
- fn `add_kernel()`
- fn `event_count()`
- fn `get_event()`
- fn `get_kernel()`
- fn `kernel_count()`
- fn `new()`
