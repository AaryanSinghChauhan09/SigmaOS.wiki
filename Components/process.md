# SigmaOS-process

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Process component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-process

## API surface

- struct `ProcessDescriptor`
- struct `ProcessTable`
- enum `ProcessState`
- enum `SchedPolicy`
- enum `ProcError`
- fn `advance_time()`
- fn `charge_cpu()`
- fn `get()`
- fn `get_mut()`
- fn `is_alive()`
- fn `is_empty()`
- fn `is_runnable()`
- fn `len()`
- fn `new()`
- fn `now()`
- fn `priority_from_nice()`
- fn `reap()`
- fn `runnable()`
- fn `set_nice()`
- fn `spawn()`
- fn `spawn_root()`
- fn `total_cpu_ms()`
- fn `transition()`
- fn `zombies()`
