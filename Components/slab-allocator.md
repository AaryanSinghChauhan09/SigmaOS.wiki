# SigmaOS-slab-allocator

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Slab allocator: per-cache object allocators

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-slab-allocator

## API surface

- struct `SlabCache`
- struct `Event`
- struct `SlabAllocator`
- enum `SlabAllocatorError`
- fn `add_event()`
- fn `add_slab_cache()`
- fn `event_count()`
- fn `get_event()`
- fn `get_slab_cache()`
- fn `new()`
- fn `slab_cache_count()`
