# SigmaOS-kernel-linux

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Kernel component - Rust implementation

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-kernel-linux

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `Syscall`
- enum `SyscallError`
- fn `to_errno()`
- struct `KernelAbi`
- fn `new()`
- fn `errno_to_str()`
