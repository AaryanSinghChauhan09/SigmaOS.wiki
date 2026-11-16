# SigmaOS-bpf-lsm

**Engine:** `security`  
**Category:** Security  
**Language:** rust

BPF LSM: eBPF-based security hooks

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bpf-lsm

## API surface

- struct `Lsm`
- struct `Event`
- struct `BpfLsm`
- enum `BpfLsmError`
- fn `add_event()`
- fn `add_lsm()`
- fn `event_count()`
- fn `get_event()`
- fn `get_lsm()`
- fn `lsm_count()`
- fn `new()`
