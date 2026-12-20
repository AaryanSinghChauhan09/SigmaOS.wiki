# SigmaOS-rwlocks

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

Writer-preferring reader/writer lock over std::sync::RwLock; stress/try CLI

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rwlocks

## API surface

- struct `RwLock`
- fn `new()`
- fn `read()`
- fn `try_read()`
- fn `write()`
- fn `try_write()`
- fn `strong_count()`
- struct `ReadGuard`
- struct `WriteGuard`
