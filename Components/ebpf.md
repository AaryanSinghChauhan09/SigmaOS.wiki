# SigmaOS-ebpf

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

eBPF subsystem: verified program loading, maps, and attachment points

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ebpf

## API surface

- struct `BpfProgram`
- struct `Event`
- struct `Ebpf`
- enum `EbpfError`
- fn `add_bpf_program()`
- fn `add_event()`
- fn `bpf_program_count()`
- fn `event_count()`
- fn `get_bpf_program()`
- fn `get_event()`
- fn `new()`
