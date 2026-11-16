# SigmaOS-syscall-dispatcher

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

System call dispatcher: table-driven syscall routing

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-syscall-dispatcher

## API surface

- struct `SyscallEntry`
- struct `Event`
- struct `SyscallDispatcher`
- enum `SyscallDispatcherError`
- fn `add_event()`
- fn `add_syscall_entry()`
- fn `event_count()`
- fn `get_event()`
- fn `get_syscall_entry()`
- fn `new()`
- fn `syscall_entry_count()`
