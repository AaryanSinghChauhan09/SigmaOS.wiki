# SigmaOS-msg-queues

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

msg queues component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-msg-queues

## API surface

- struct `MsgQueue`
- fn `parse_ipcs()`
- fn `live()`
- struct `KernelQueue`
- fn `parse_proc_sysvipc()`
- fn `live_kernel()`
- struct `MsgLimits`
- fn `limits()`
- fn `near_full()`
- fn `world_writable()`
