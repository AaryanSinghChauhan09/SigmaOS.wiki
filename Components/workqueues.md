# SigmaOS-workqueues

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel workqueues: deferred work scheduling

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-workqueues

## API surface

- struct `WorkqueuesItem`
- struct `Event`
- struct `Workqueues`
- enum `WorkqueuesError`
- fn `add_event()`
- fn `add_workqueues_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_workqueues_item()`
- fn `new()`
- fn `workqueues_item_count()`
