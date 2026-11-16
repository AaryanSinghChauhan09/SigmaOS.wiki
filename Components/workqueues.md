# SigmaOS-workqueues

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Kernel workqueues: deferred work scheduling

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-workqueues

## API surface

- struct `WorkItem`
- struct `Event`
- struct `Workqueues`
- enum `WorkqueuesError`
- fn `add_event()`
- fn `add_work_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_work_item()`
- fn `new()`
- fn `work_item_count()`
