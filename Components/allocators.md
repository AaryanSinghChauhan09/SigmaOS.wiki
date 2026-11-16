# SigmaOS-allocators

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Low-level Rust memory allocation primitives for SigmaOS, currently comprising a buddy frame allocator and slab allocation/cache code.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-allocators

## API surface

- struct `Allocator`
- struct `Block`
- struct `AllocatorRegistry`
- enum `AllocatorRegistryError`
- fn `add_config()`
- fn `add_item()`
- fn `config_count()`
- fn `count()`
- fn `get_item()`
- fn `new()`
- fn `set_enabled()`
