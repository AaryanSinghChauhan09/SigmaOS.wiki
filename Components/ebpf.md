# SigmaOS-ebpf

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

eBPF subsystem: verified program loading, maps, and attachment points

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-ebpf

## API surface

- struct `EbpfItem`
- struct `Event`
- struct `Ebpf`
- enum `EbpfError`
- fn `add_ebpf_item()`
- fn `add_event()`
- fn `ebpf_item_count()`
- fn `event_count()`
- fn `get_ebpf_item()`
- fn `get_event()`
- fn `new()`
