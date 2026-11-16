# SigmaOS-buddy-allocator

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Buddy allocator: power-of-two page block allocator

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-buddy-allocator

## API surface

- struct `FreeBlock`
- struct `Event`
- struct `BuddyAllocator`
- enum `BuddyAllocatorError`
- fn `add_event()`
- fn `add_free_block()`
- fn `event_count()`
- fn `free_block_count()`
- fn `get_event()`
- fn `get_free_block()`
- fn `new()`
