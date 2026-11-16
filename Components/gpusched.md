# SigmaOS-gpusched

**Engine:** `gpu_scheduler`  
**Category:** Graphics  
**Language:** rust

GPU scheduling and resource management with task prioritization and preemption

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-gpusched

## API surface

- struct `GpuschedItem`
- struct `Event`
- struct `Gpusched`
- enum `GpuschedError`
- fn `add_event()`
- fn `add_gpusched_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_gpusched_item()`
- fn `gpusched_item_count()`
- fn `new()`
