# SigmaOS-mutexes

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Mutex primitives — SigmaMutex with try_lock/lock_timeout + named MutexRegistry; stress/timeout/try CLI

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mutexes

## API surface

- struct `SigmaMutex`
- fn `new()`
- fn `lock()`
- fn `try_lock()`
- fn `lock_timeout()`
- fn `is_poisoned()`
- fn `into_inner()`
- struct `MutexRegistry`
- fn `global()`
- fn `get()`
- fn `len()`
- fn `is_empty()`
