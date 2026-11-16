# SigmaOS-syscall-dispatcher

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

System call dispatcher: table-driven syscall routing

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-syscall-dispatcher

## API surface

- struct `Dispatcher`
- struct `Event`
- struct `SyscallDispatcher`
- enum `SyscallDispatcherError`
- fn `add_dispatcher()`
- fn `add_event()`
- fn `dispatcher_count()`
- fn `event_count()`
- fn `get_dispatcher()`
- fn `get_event()`
- fn `new()`
