# SigmaOS-buddy-allocator

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Buddy allocator: power-of-two page block allocator

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-buddy-allocator

## API surface

- struct `Allocator`
- struct `Event`
- struct `BuddyAllocator`
- enum `BuddyAllocatorError`
- fn `add_allocator()`
- fn `add_event()`
- fn `allocator_count()`
- fn `event_count()`
- fn `get_allocator()`
- fn `get_event()`
- fn `new()`
