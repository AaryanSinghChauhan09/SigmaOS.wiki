# SigmaOS-process

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Process component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-process

## API surface

- enum `ProcessState`
- fn `is_alive()`
- fn `is_runnable()`
- enum `SchedPolicy`
- struct `ProcessDescriptor`
- fn `total_cpu_ms()`
- enum `ProcError`
- struct `ProcessTable`
- fn `new()`
- fn `len()`
- fn `is_empty()`
- fn `get()`
- fn `get_mut()`
- fn `advance_time()`
- fn `now()`
- fn `spawn()`
- fn `spawn_root()`
- fn `priority_from_nice()`
- fn `set_nice()`
- fn `transition()`
- fn `reap()`
- fn `zombies()`
- fn `runnable()`
- fn `charge_cpu()`
- fn `iter()`
- fn `to_json()`
- fn `from_json()`
