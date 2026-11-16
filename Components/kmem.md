# SigmaOS-kmem

**Engine:** `memory_allocator`  
**Category:** Memory  
**Language:** rust

Kernel memory allocator with slab allocation, page management, and memory statistics

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kmem

## API surface

- struct `KmemItem`
- struct `Event`
- struct `Kmem`
- enum `KmemError`
- fn `add_event()`
- fn `add_kmem_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_kmem_item()`
- fn `kmem_item_count()`
- fn `new()`
