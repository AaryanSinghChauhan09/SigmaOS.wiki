# SigmaOS-memory-shrinker

**Engine:** `memory_manager`  
**Category:** Memory  
**Language:** rust

Memory shrinking and cache management with page cache control and reclaim strategies

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-memory-shrinker

## API surface

- struct `Memory`
- struct `Event`
- struct `MemoryShrinker`
- enum `MemoryShrinkerError`
- fn `add_event()`
- fn `add_memory()`
- fn `event_count()`
- fn `get_event()`
- fn `get_memory()`
- fn `memory_count()`
- fn `new()`
