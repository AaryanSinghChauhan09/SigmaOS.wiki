# SigmaOS-futex

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Futex: fast userspace mutex wait/wake primitives

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-futex

## API surface

- struct `FutexWaiter`
- struct `Event`
- struct `Futex`
- enum `FutexError`
- fn `add_event()`
- fn `add_futex_waiter()`
- fn `event_count()`
- fn `futex_waiter_count()`
- fn `get_event()`
- fn `get_futex_waiter()`
- fn `new()`
