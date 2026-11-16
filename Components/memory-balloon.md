# SigmaOS-memory-balloon

**Engine:** `memory_manager`  
**Category:** Memory  
**Language:** rust

Dynamic memory ballooning and virtual memory management with page swapping and compression

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-memory-balloon

## API surface

- struct `Memory`
- struct `Event`
- struct `MemoryBalloon`
- enum `MemoryBalloonError`
- fn `add_event()`
- fn `add_memory()`
- fn `event_count()`
- fn `get_event()`
- fn `get_memory()`
- fn `memory_count()`
- fn `new()`
