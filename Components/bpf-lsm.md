# SigmaOS-bpf-lsm

**Engine:** `security`  
**Category:** Security  
**Language:** rust

BPF LSM: eBPF-based security hooks

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bpf-lsm

## API surface

- struct `LsmHook`
- struct `Event`
- struct `BpfLsm`
- enum `BpfLsmError`
- fn `add_event()`
- fn `add_lsm_hook()`
- fn `event_count()`
- fn `get_event()`
- fn `get_lsm_hook()`
- fn `lsm_hook_count()`
- fn `new()`
