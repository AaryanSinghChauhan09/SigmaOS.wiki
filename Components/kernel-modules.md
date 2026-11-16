# SigmaOS-kernel-modules

**Engine:** `common_lib`  
**Category:** Kernel  
**Language:** rust

Kernel module registry: deps, topo load order, refcounted unload for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-modules

## API surface

- struct `KernelModule`
- struct `ModuleRegistry`
- enum `ModuleState`
- enum `ModuleError`
- fn `blacklist_add()`
- fn `blacklist_remove()`
- fn `can_transition_to()`
- fn `get()`
- fn `get_mut()`
- fn `is_blacklisted()`
- fn `is_loaded()`
- fn `load()`
- fn `loaded()`
- fn `module_put()`
- fn `new()`
- fn `register()`
- fn `resolve_load_order()`
- fn `transition()`
- fn `try_module_get()`
- fn `unload()`
- fn `with_deps()`
- fn `with_license()`
