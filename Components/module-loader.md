# SigmaOS-module-loader

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel module loader: load/unload/loadable modules

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-module-loader

## API surface

- struct `Loader`
- struct `Event`
- struct `ModuleLoader`
- enum `ModuleLoaderError`
- fn `add_event()`
- fn `add_loader()`
- fn `event_count()`
- fn `get_event()`
- fn `get_loader()`
- fn `loader_count()`
- fn `new()`
